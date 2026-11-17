# Run Moodle 4.5 on a Mac

Reproduces the setup we used on Linux. Tested path: official `moodle-docker`
with PostgreSQL. Written for an Intel MacBook (16 GB RAM), but Apple silicon
works too.

Moodle uses about 1-2 GB of RAM, so it is the easy one.

## 1. Prerequisites

- **Docker Desktop for Mac**: https://www.docker.com/products/docker-desktop/
  (or `brew install --cask docker`). Open it once so it finishes starting.
- **git**: `xcode-select --install`, or `brew install git`.
- About 5 GB of free disk.

Check:

```bash
docker --version
docker compose version
git --version
```

## 2. Download the code

We keep everything under `~/lms`. Any folder works, but then change the path in
step 3.

```bash
mkdir -p ~/lms && cd ~/lms

# Moodle 4.5 LTS. --depth 1 skips history and is much faster (the notes do not need it).
git clone --depth 1 -b MOODLE_405_STABLE https://github.com/moodle/moodle.git

# Moodle's official Docker kit
git clone https://github.com/moodlehq/moodle-docker.git
```

We studied `moodle-docker` at commit `f0583ec`. The latest version should also
work. To match exactly: `git -C moodle-docker checkout f0583ec`.

## 3. Configure

Copy the official config template into Moodle. This is the only file added to
the Moodle source:

```bash
cp ~/lms/moodle-docker/config.docker-template.php ~/lms/moodle/config.php
```

Create `~/lms/moodle-docker/env.local.sh`:

```bash
#!/usr/bin/env bash
# Moodle (moodle-docker) local environment. Source before any bin/moodle-docker-* command.
export MOODLE_DOCKER_WWWROOT="$HOME/lms/moodle"   # Moodle source the webserver mounts
export MOODLE_DOCKER_DB=pgsql                      # PostgreSQL
export MOODLE_DOCKER_WEB_PORT=8000                 # http://localhost:8000
export COMPOSE_PROJECT_NAME=moodlelms              # keeps this stack separate from other Docker projects
```

## 4. Start it

```bash
cd ~/lms/moodle-docker
source ./env.local.sh
bin/moodle-docker-compose up -d
bin/moodle-docker-wait-for-db
```

The first run downloads images, so it takes a few minutes.

## 5. One-time database install

Run this once on a fresh setup. **Choose your own admin password** instead of
the placeholder:

```bash
bin/moodle-docker-compose exec webserver php admin/cli/install_database.php \
  --agree-license \
  --fullname="LMS Reference (Moodle 4.5)" \
  --shortname="LMSREF" \
  --summary="Local Moodle 4.5 reference for architecture study" \
  --adminuser="admin" \
  --adminpass="CHOOSE-A-PASSWORD" \
  --adminemail="admin@example.com"
```

Moodle may require a password with upper case, lower case, a digit and a symbol.

## 6. Use it

- Site: http://localhost:8000 (log in as `admin` with the password you chose)
- Captured email (Mailpit): http://localhost:8000/_/mail

## Daily commands

Always start with `cd ~/lms/moodle-docker && source ./env.local.sh`.

| Do this | Command |
|---------|---------|
| Stop (keeps your data) | `bin/moodle-docker-compose stop` |
| Start again | `bin/moodle-docker-compose start` |
| See status | `bin/moodle-docker-compose ps` |
| Logs | `bin/moodle-docker-compose logs --tail=100 webserver` |
| Run a Moodle CLI script | `bin/moodle-docker-compose exec webserver php admin/cli/cfg.php --name=release` |

## Warnings

- **Use `stop` and `start`, not `down`.** `down` removes the containers. The
  database survives, but uploaded files do not: `moodledata` lives inside the
  webserver container in this setup (verified with `docker inspect`).
- **Never run `down -v` unless you want to wipe everything.** It deletes the
  database volume.
- Your old Linux data is not carried over. This is a fresh Moodle. That is fine
  for study; recreate any test courses you want.

## Troubleshooting

- **"Unable to connect" on port 8000:** the containers are stopped. Run
  `bin/moodle-docker-compose start`.
- **Port 8000 in use:** change `MOODLE_DOCKER_WEB_PORT` in `env.local.sh`, then
  `down` and `up -d` (see the warning above first).
- **Slow pages on Mac:** the Moodle source is shared into Docker from your Mac
  disk. In Docker Desktop, Settings, General, make sure **VirtioFS** is selected
  as the file sharing implementation.
- **Docker is out of memory:** Docker Desktop, Settings, Resources, Memory.
