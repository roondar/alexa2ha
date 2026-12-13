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

Set the host cookie directory and start the service. Compose mounts that
directory read-only at `/cookies` and sets `COOKIE_PATH` to
`/cookies/alexa_media.cookies`, the file the process opens. The directory
must contain the copy described in Troubleshooting, not Home Assistant's
original cookie file.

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

The source file is root-owned and mode `0600`, so the refresh has to run as
root. Edit root's crontab with `sudo crontab -e`. Find the container's `app`
uid and gid first. The image entrypoint is Python, so replace it:

```bash
docker compose run --rm --entrypoint id scraper
```

`id` prints the uid and gid inside the container. Use those numbers when they
are the same on the host. Under rootless Docker or userns-remap, use the host
uid and gid that map to `app` instead.

Write the copy into the destination directory, then rename it over the target.
`install` creates a complete file, and `mv -f` in the same directory replaces
the name atomically, so the container never reads a partial file. Mode `0600`
keeps the Amazon session cookies unreadable by other local users:

```bash
mkdir -p /srv/alexa2ha/cookies
install -o <uid> -g <gid> -m 0600 \
  /srv/home-assistant/config/.storage/alexa_media.cookies \
  /srv/alexa2ha/cookies/alexa_media.cookies.tmp
mv -f /srv/alexa2ha/cookies/alexa_media.cookies.tmp \
  /srv/alexa2ha/cookies/alexa_media.cookies
```

A root crontab line, with those ids filled in:

```bash
*/5 * * * * install -o <uid> -g <gid> -m 0600 /srv/home-assistant/config/.storage/alexa_media.cookies /srv/alexa2ha/cookies/alexa_media.cookies.tmp && mv -f /srv/alexa2ha/cookies/alexa_media.cookies.tmp /srv/alexa2ha/cookies/alexa_media.cookies
```

Mount the directory read-only and point `COOKIE_PATH` at the file inside it.
The example Compose file uses `/srv/alexa2ha/cookies:/cookies:ro` and
`COOKIE_PATH=/cookies/alexa_media.cookies`. Keep the copy out of shared
locations and remove it if you stop using it.

Running as root is a fallback. Set `user: "0:0"` on the `scraper` service in
`docker-compose.yml`. Root in the container can then read a root-owned mode
`0600` cookie file. With rootless Docker or userns-remap, `user: "0:0"` maps
to an unprivileged host UID and still cannot read that file; use the copy
above instead. This fallback needs a directory mount as well, because Home
Assistant replaces the cookie file and a single-file bind mount would pin the
old inode. Mount Home Assistant's `.storage` directory, or the copy directory,
read-only and point `COOKIE_PATH` at the file inside it. Running as root also
creates a root-owned state database in the data volume. Before switching the
service back to the `app` user, `chown` the state directory and database to
that user, or later writes fail.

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
