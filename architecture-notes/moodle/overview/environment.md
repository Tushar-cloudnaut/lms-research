# Environment Operations Runbook

How to run, stop, reset, and troubleshoot the local Moodle 4.5 reference stack.
This is the authoritative command reference; the root `README.md` only
summarizes it.

> Verified working on: Linux Mint 22.3 (Ubuntu 24.04 base), Docker 29.8.1,
> Docker Compose v5.5.1, 31 GB RAM, 8 cores.

## What is running

The official `moodlehq/moodle-docker` harness runs five containers under the
Compose project **`moodlelms`**:

| Container | Image | Role |
|-----------|-------|------|
| `moodlelms-webserver-1` | `moodlehq/moodle-php-apache:8.3` | Apache + PHP 8.3, serves Moodle. Bound to `127.0.0.1:8000`. |
| `moodlelms-db-1` | `postgres:17` | PostgreSQL database (internal port 5432, not published). |
| `moodlelms-mailpit-1` | `axllent/mailpit:v1.10` | Catches all outgoing mail; UI at `/_/mail`. |
| `moodlelms-selenium-1` | `selenium/standalone-firefox:4` | Browser for Behat tests (not needed for manual study). |
| `moodlelms-exttests-1` | `moodlehq/moodle-exttests` | External-files test fixture server. |

- **Site URL:** http://localhost:8000
- **Mailpit UI:** http://localhost:8000/_/mail
- **Admin login:** `admin` / `<your-password>`
  - This is a **throwaway, local-only** password for a container bound to
    `127.0.0.1`. It is not a secret to protect and must never be reused for any
    real deployment.

## Reproducible environment variables

All settings live in `moodle-docker/env.local.sh` (committed). Every harness
command must be run with these sourced:

```bash
cd moodle-docker
source ./env.local.sh
```

Values:

| Variable | Value | Why |
|----------|-------|-----|
| `MOODLE_DOCKER_WWWROOT` | `/home/tushar/LMS/moodle` | Moodle source the webserver mounts |
| `MOODLE_DOCKER_DB` | `pgsql` | PostgreSQL (default tag `postgres:17`) |
| `MOODLE_DOCKER_WEB_PORT` | `8000` | Serve on `localhost:8000` |
| `COMPOSE_PROJECT_NAME` | `moodlelms` | Isolate from other Docker projects |

## Day-to-day commands

All commands assume `cd moodle-docker && source ./env.local.sh` first.

### Start (from cold, or after a `down`)
```bash
bin/moodle-docker-compose up -d        # create & start containers (detached)
bin/moodle-docker-wait-for-db          # block until PostgreSQL accepts connections
```
First run also needs the DB initialized (see "One-time database install").

### Stop WITHOUT losing data (recommended for pausing)
```bash
bin/moodle-docker-compose stop         # stops containers, keeps them + data
```

### Restart previously stopped containers
```bash
bin/moodle-docker-compose start
```

### Rebuild containers (keeps data volumes)
```bash
bin/moodle-docker-compose down         # removes containers + network, KEEPS volumes
bin/moodle-docker-compose up -d
bin/moodle-docker-wait-for-db
```
Use this after changing env vars or image tags. The **database** survives
because it lives in a Docker named volume. **Caveat (verified with
`docker inspect`):** `moodledata` (`/var/www/moodledata`: uploaded files, caches)
is *not* a volume or bind mount in this harness. It lives inside the webserver
container, so `down` (which removes containers) would lose uploaded files.
`stop`/`start` are always safe.

### Check status / health
```bash
bin/moodle-docker-compose ps
```

### View logs
```bash
bin/moodle-docker-compose logs --tail=100 webserver
bin/moodle-docker-compose logs -f db          # follow DB logs
```

### Open a shell in the webserver (for CLI scripts, Graphify DB introspection, etc.)
```bash
bin/moodle-docker-compose exec webserver bash
# e.g. run any Moodle CLI script:
bin/moodle-docker-compose exec webserver php admin/cli/cfg.php --name=release
```

## One-time database install

Only needed once per fresh set of volumes (already done for the current stack):

```bash
bin/moodle-docker-compose exec webserver php admin/cli/install_database.php \
  --agree-license \
  --fullname="LMS Reference (Moodle 4.5)" \
  --shortname="LMSREF" \
  --summary="Local Moodle 4.5 reference for architecture study" \
  --adminuser="admin" \
  --adminpass="<your-password>" \
  --adminemail="admin@example.com"
```

## Reset (DESTRUCTIVE — requires explicit approval)

> ⚠️ The following **deletes all Moodle data** (database + moodledata) for this
> project. It is irreversible. Do not run it without a clear decision to wipe
> the site. After this, you must re-run the one-time database install.

```bash
bin/moodle-docker-compose down -v      # -v also removes the named volumes (the database)
```

To rebuild from scratch after a reset:
```bash
bin/moodle-docker-compose up -d
bin/moodle-docker-wait-for-db
# then re-run the "One-time database install" command above
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `up` fails: port 8000 already allocated | Another process/container bound to 8000 | `ss -ltnp \| grep :8000`; stop the other process or set `MOODLE_DOCKER_WEB_PORT` to a free port and `down && up -d`. |
| Site returns 500 / "database not ready" right after `up` | Hit the site before PostgreSQL finished starting | Run `bin/moodle-docker-wait-for-db` and retry. |
| Pages show "Error: dmlconnectionexception" | DB container down or still starting | `bin/moodle-docker-compose ps`; check `logs db`; wait for DB. |
| Continuously logged out after entering correct credentials | Stale cookies for `localhost` from another app | Clear cookies for `localhost` in the browser (documented behavior in moodle-docker README). |
| Changes to `config.php` or env vars not taking effect | Containers still running old config | `down && up -d` (not just `stop/start`). |
| CLI script "Please set $CFG->dataroot" etc. | Running CLI on host instead of in container | Always wrap CLI in `bin/moodle-docker-compose exec webserver php ...`. |
| Need to see mail Moodle "sent" | SMTP is captured by Mailpit, not delivered | Open http://localhost:8000/_/mail. |

## Notes

- The only file added to the Moodle source tree is `moodle/config.php`, copied
  verbatim from the official `moodle-docker/config.docker-template.php`. No
  Moodle core source is modified. `config.php` is git-ignored by Moodle.
- `stop`/`start` preserve both containers and data. `down` preserves data
  (volumes) but removes containers. Only `down -v` destroys data.
