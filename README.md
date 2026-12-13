# Alexa to Home Assistant Shopping List Sync

This service polls the Alexa shopping list, forwards incomplete items to a
Home Assistant webhook, and marks them complete in Alexa only after Home
Assistant accepts them.

## Requirements

- Docker and Docker Compose
- Python 3.14.7 for local development and CI
- Home Assistant with a webhook automation and the `todo.shopping_list`
  entity
- `alexa_media_player` v5.15.6 or newer, which exports an
  `alexapy.cookies` JSON file

Pickle cookie files are deliberately rejected. This avoids executing an
untrusted serialization format; regenerate the cookie file with the current
Alexa integration if necessary.

## Configuration

Copy `.env.example` to `.env` and set at least:

```dotenv
HA_WEBHOOK_URL=http://homeassistant.local:8123/api/webhook/your-webhook-id
AMAZON_URL=https://www.amazon.fr
COOKIE_PATH=/cookies/alexa_media.cookies
```

The service validates URLs, the cookie file, logging, and all positive numeric
settings before starting. The default poll interval is 60 seconds. The
optional `--interval` command-line argument overrides
`POLL_INTERVAL_SECONDS`.

Alexa's `getlistitems` response may contain more than one list. The service
selects the entry whose `listInfo.listType` is `SHOPPING_LIST`; it does not
assume that the first `listItems` entry is the shopping list. A valid empty
shopping list is treated as a successful empty result. Missing or malformed
shopping-list data fails closed for that polling cycle.

`STATE_PATH` points to a small SQLite registry. Once Home Assistant confirms an
item, its Amazon identifier is stored before the Amazon completion call. If
Amazon is temporarily unavailable, the next cycle retries completion without
posting a duplicate item to Home Assistant. `HEARTBEAT_PATH` is updated after
successful cycles and is used by the Docker healthcheck.

## Docker Compose

For normal deployments, use a stable release image: `latest` tracks the most
recent stable release, while a version tag such as `1.0.0` pins an exact
release. The legacy `ghcr.io/roondar/alexa2ha:main` tag is no longer
published and must not be used for new deployments.

Before starting the service, create the dedicated host cookie directory and
perform the initial cookie copy using the steps in Troubleshooting below.
Compose mounts that directory read-only at `/cookies` and sets `COOKIE_PATH`
to `/cookies/alexa_media.cookies`. Do not mount Home Assistant's original
`.storage` directory.

```bash
export ALEXA_COOKIES_DIR=/srv/alexa2ha/cookies
docker compose up -d --build
docker compose logs -f scraper
```

Compose stores the SQLite state in a named volume and runs the image as an
unprivileged user. It does not mount the source tree into the production
container. Older deployments that bind-mount the repository (for example
`.:/usr/src/app`) should remove that mount, otherwise an old local
`main.py` can override code from a newly pulled image.

### Migrating an existing deployment

The example Compose configuration has changed from a single-file bind mount
to a directory bind mount. Existing custom Compose files are not changed by
an image upgrade, but users adopting the new example must migrate before
recreating the container:

1. Create the dedicated cookie directory and configure the refresh script
   below. Run it once successfully before starting the new container.
2. Replace `ALEXA_COOKIES_PATH` with `ALEXA_COOKIES_DIR` in the host or Compose
   `.env` configuration. Replace the old `/cookie.cookies` bind mount with
   the dedicated directory mounted at `/cookies:ro`.
3. Set `COOKIE_PATH=/cookies/alexa_media.cookies` in any custom configuration
   or environment override. In the example Compose file, `environment` takes
   precedence over `env_file`.
4. Keep the existing SQLite state volume and recreate only the service with
   `docker compose up -d --build`. Check its logs and health before removing
   obsolete cookie-copy jobs or files. Do not delete the state volume.

To verify which image a running container was created from, run:

```bash
docker inspect alexa2ha --format '{{.Config.Image}}'
```

If your container has another name, replace `alexa2ha` accordingly.

The Home Assistant automation can use:

```yaml
alias: Alexa shopping list
trigger:
  - platform: webhook
    webhook_id: your-webhook-id
    allowed_methods: [POST]
    local_only: true
action:
  - action: todo.add_item
    target:
      entity_id: todo.shopping_list
    data:
      item: "{{ trigger.json.name }}"
mode: single
```

## Troubleshooting

### `Failed to load JSON cookies ... [Errno 13] Permission denied`

```text
ERROR - Failed to load JSON cookies from /cookies/alexa_media.cookies: [Errno 13] Permission denied: '/cookies/alexa_media.cookies' (running as uid=... gid=...)
ERROR - No cookies loaded
```

The container then never completes a polling cycle, so the heartbeat file is
not updated and the Docker healthcheck reports `unhealthy`.

This happens when the cookie file is not readable by the user inside the
container. The image runs as the unprivileged `app` user. Home Assistant
normally runs as root and `alexa_media_player` writes its cookie file as
root-owned with mode `0600`, so `app` cannot open it. Home Assistant also
rewrites the file, so changing its permissions on the host does not stick.

Keep the container unprivileged. Copy the cookie file into its own directory
and mount that directory read-only. Do not bind-mount the cookie file itself.
A single-file bind mount pins the inode, so when Home Assistant replaces the
file the container keeps reading the old one. A directory mount follows the
replacement.

The source file in this setup is root-owned and mode `0600`, so the refresh
must run as root on the host. Create a dedicated directory before using
Compose. Ensure that `/srv/alexa2ha` and its parent directories are trusted,
root-controlled, not symlinks, and not writable by unprivileged users:

```bash
sudo install -d -o root -g root -m 0755 /srv/alexa2ha/cookies
```

The directory is root-owned and writable only by root. Its mode allows
container users to traverse it, including mapped users under rootless Docker;
only the file owner (and privileged host processes) can read the cookie
contents because the file uses `0600`. Do not store other secrets here.

Find the container's `app` UID and GID with `user:` left commented out. The
image entrypoint is Python, so replace it:

```bash
docker compose run --rm --build --entrypoint id scraper
```

`id` prints the UID and GID inside the container. Use those numbers when they
are the same on the host. Under rootless Docker or userns-remap, use the host
UID and GID that map to `app` instead.

Create `/usr/local/sbin/alexa2ha-refresh-cookies` on the host with the
following contents. Replace the source path with your actual cookie filename
(which may include your Amazon email address), and replace both ID placeholders
with the numeric host IDs identified above. The script and its parent directory
must be root-controlled and not writable by unprivileged users.

```sh
#!/bin/sh
set -eu
umask 077

source_file='/srv/home-assistant/config/.storage/alexa_media.cookies'
cookie_dir='/srv/alexa2ha/cookies'
app_uid='REPLACE_WITH_HOST_UID'
app_gid='REPLACE_WITH_HOST_GID'

tmp_file=$(mktemp "$cookie_dir/.alexa_media.cookies.XXXXXXXX")
trap 'rm -f -- "$tmp_file"' EXIT
trap 'exit 1' HUP INT TERM

install -o "$app_uid" -g "$app_gid" -m 0600 -- "$source_file" "$tmp_file"
mv -fT -- "$tmp_file" "$cookie_dir/alexa_media.cookies"
```

The temporary file has a unique name and is created privately inside the
trusted directory. The rename publishes the completed copy atomically; a failed
copy leaves the previous destination in place. This assumes Home Assistant
publishes a complete source file; a destination-side atomic rename cannot
repair an incomplete source file.

Secure the script and run the initial copy before starting the container:

```bash
sudo chown root:root /usr/local/sbin/alexa2ha-refresh-cookies
sudo chmod 0700 /usr/local/sbin/alexa2ha-refresh-cookies
sudo /usr/local/sbin/alexa2ha-refresh-cookies
```

Then edit root's crontab with `sudo crontab -e` and add:

```cron
*/5 * * * * /usr/local/sbin/alexa2ha-refresh-cookies
```

Check that the job succeeds after cookie updates. Mount only the dedicated
directory read-only and point `COOKIE_PATH` at the file inside it. The example
Compose file uses `/srv/alexa2ha/cookies:/cookies:ro` and
`COOKIE_PATH=/cookies/alexa_media.cookies`. Keep the copy out of shared
locations and remove it and the refresh job if you stop using the service.

Running as root is a last-resort fallback on rootful Docker without user
namespace remapping. Set `user: "0:0"` on the `scraper` service if absolutely
necessary. Keep the dedicated cookie directory mounted read-only and continue
refreshing the copy (use host UID/GID 0 for the copy if necessary). Do not
mount the entire Home Assistant `.storage` directory: it may contain other
credentials and sensitive configuration that the service does not need.
With rootless Docker or userns-remap, container root maps to an unprivileged
host UID and cannot necessarily read a root-owned `0600` file.
Prefer fixing the mapped ownership of the copy instead.

Running as root can also create a root-owned state database and SQLite sidecar
files in the data volume. Before switching back to `app`, stop the service and
restore ownership of the state directory and its contents to that user,
including any SQLite sidecar files. Restore the cookie copy ownership and
refresh script IDs as well. Do not remove the state database.

## Local development

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
cp .env.example .env  # edit paths and URLs
python main.py --interval 60
```

Run the checks with `ruff check .`, `mypy main.py`, and `python -m pytest -q`.

## Reliability and security behavior

- Every HTTP operation has connect/read timeouts. Amazon GET/PUT requests use
  bounded retries for 429 and transient 5xx responses; the webhook POST is not
  automatically retried because that could duplicate an item.
- SIGTERM and SIGINT stop the polling loop promptly, which makes Docker
  restarts graceful.
- Cookie contents and webhook payloads are never logged. Keep `.env` and the
  cookie file outside version control.
- The SQLite registry is intended for one running instance. Exactly-once
  delivery cannot be guaranteed if the process crashes in the tiny interval
  between Home Assistant's response and the SQLite commit; Home Assistant-side
  idempotency is required for that absolute guarantee.

## Releases and container tags

The GitHub Actions workflow runs checks for pull requests and for pushes to
`main` and `beta/*`. A push to `main` is tested but does **not** publish a
`:main` container image. Stable deployments should use `latest` or an exact
stable version tag.

It publishes to GHCR only for the following refs:

- `vX.Y.Z` publishes `X.Y.Z`, `X.Y`, `X`, and `latest`, then creates a stable
  GitHub Release with generated notes.
- `vX.Y.Z-alpha.N`, `vX.Y.Z-beta.N`, and `vX.Y.Z-rc.N` publish only the exact
  version tag and create a GitHub prerelease. They never move `latest`.
- `beta/<name>` publishes `beta-<name>`,
  `beta-<name>-sha-<12-character-sha>`, and the shared `beta` tag. Branch names
  use letters, numbers, `.`, `_`, and `-`; the Docker slug is lower-case.

The shared `beta` tag is intentionally mobile. Beta workflows use a common
concurrency group so a newer beta push cancels an older one before it can
replace the alias. The SHA tag remains available to pin an exact build.

Tags beginning with `v` that do not match one of the formats above fail before
GHCR login or publication. Do not create release tags from an unverified local
working tree: run the checks, commit to `main`, and then create and push the
version tag, for example:

```bash
git tag v1.2.3
git push origin v1.2.3
```
