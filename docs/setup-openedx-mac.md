# Run Open edX (Teak) on a Mac

Reproduces the setup we used on Linux, using **Tutor**, the official Open edX
installer. Written for an Intel MacBook Pro with 16 GB RAM.

## Read this first: Open edX is heavy

Open edX starts about 11 containers (LMS, Studio, two workers, MySQL, MongoDB,
Redis, search, mail, a web proxy and the frontend apps).

On our 31 GB Linux machine we measured:

- about **4.5 GB RAM** when idle, rising to **7-9 GB** when actively used
- about **17 GB of disk** for Docker images
- roughly **30-40 minutes** for the first launch (image downloads plus about
  1,200 database setup steps). Expect longer on a 2 GHz quad-core.

On a 16 GB Mac this works, with these rules:

1. **Give Docker enough memory.** Docker Desktop, Settings, Resources, Memory:
   set **9-10 GB**. Less than 8 GB risks crashes during first setup.
2. **Do not run Moodle at the same time.** Stop it first (`stop`, not `down`).
3. **Close other heavy apps** (browsers with many tabs, IDEs) during the first launch.
4. **Do not interrupt the first launch.** See "If the first launch breaks" below.

If you only want to read how Open edX works, you do **not** need to run it. The
architecture notes were written from the source code. A source-only option is at
the bottom.

## 1. Prerequisites

- **Docker Desktop for Mac** (`brew install --cask docker`), started at least once.
- **uv**, a fast Python tool installer: `brew install uv`.
- Ports **80 and 443** free on your Mac. Check:
  `lsof -nP -iTCP:80 -sTCP:LISTEN` should print nothing.
- Internet access. The site names resolve to your own machine through public DNS
  (see the fallback in Troubleshooting).

## 2. Install Tutor

We used Tutor 20.0.5, which installs Open edX **Teak**. Pin it:

```bash
uv tool install "tutor[full]==20.0.5"
tutor --version      # expect: tutor, version 20.0.5
```

## 3. Configure

Keep Tutor's config inside your project folder so it is easy to find and delete:

```bash
mkdir -p ~/lms/openedx && cd ~/lms/openedx
```

Create `~/lms/openedx/env.local.sh`:

```bash
#!/usr/bin/env bash
# Open edX (Tutor) local environment. Source this before running `tutor`.
export TUTOR_ROOT="$HOME/lms/openedx/tutor-root"
export TUTOR_PLUGINS_ROOT="$TUTOR_ROOT/plugins"
```

Then:

```bash
mkdir -p tutor-root
source ./env.local.sh
tutor config save --set LMS_HOST=local.openedx.io --set CMS_HOST=studio.local.openedx.io
```

> `tutor-root/config.yml` contains generated secrets, including a private
> signing key. Never commit `tutor-root/` to git.

## 4. Launch (the long step)

Run it detached with a log file, so closing a terminal cannot kill it halfway:

```bash
cd ~/lms/openedx
source ./env.local.sh
nohup tutor local launch -I > launch.log 2>&1 &
```

Watch progress:

```bash
tail -f launch.log        # Ctrl+C stops watching, not the launch
```

It is finished when the log ends with a list of URLs such as
`http://local.openedx.io`. Check that the job is gone:
`pgrep -f "tutor local launch" || echo finished`.

## 5. Create your admin user

`launch` does not create one. **Choose your own password:**

```bash
tutor local do createuser --staff --superuser --password 'CHOOSE-A-PASSWORD' admin admin@example.com
```

## 6. Use it

| What | URL |
|------|-----|
| Learner site (LMS) | http://local.openedx.io |
| Studio (build courses) | http://studio.local.openedx.io |
| Login page | http://apps.local.openedx.io/authn/login |

Log in with `admin@example.com` (username `admin`) and your password.
Good first test: in Studio create a course and a unit, publish it, then view it
on the learner site.

## Daily commands

Always start with `cd ~/lms/openedx && source ./env.local.sh`.

| Do this | Command |
|---------|---------|
| Stop (keeps your data) | `tutor local stop` |
| Start again | `tutor local start -d` (give it a minute or two) |
| See what is running | `tutor local status` |
| Logs for the LMS | `tutor local logs --tail=100 lms` |
| Memory per container | `docker stats --no-stream` |

Your data lives in plain folders under `~/lms/openedx/tutor-root/data/`
(`mysql`, `mongodb`, `redis`, and others), so `stop` and `start` never lose it.

## If the first launch breaks

**Symptom:** the site shows HTTP 500, and the log or `tutor local logs lms`
mentions `Site matching query does not exist`. This means the database was never
fully set up.

**Another symptom:** the launch crashes with
`Table '...' already exists`. This happened to us after an interrupted launch
left a half-built table behind.

**Fix.** This drops the Open edX database, so only do it on a fresh setup that
holds nothing you want to keep:

```bash
cd ~/lms/openedx && source ./env.local.sh
docker exec tutor_local-mysql-1 sh -c \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE IF EXISTS openedx; CREATE DATABASE openedx CHARACTER SET utf8mb4;"'
nohup tutor local launch -I > launch.log 2>&1 &
```

Then create the admin user again (step 5).

## Troubleshooting

- **`local.openedx.io` does not load:** these names normally resolve to
  `127.0.0.1` through public DNS. If your network blocks that, add this line to
  `/etc/hosts` (`sudo nano /etc/hosts`):

  ```text
  127.0.0.1 local.openedx.io studio.local.openedx.io apps.local.openedx.io meilisearch.local.openedx.io
  ```
- **Everything is slow or containers keep restarting:** Docker is out of memory.
  Raise it in Docker Desktop, Settings, Resources, and stop Moodle.
- **Port 80 already in use:** stop whatever is using it, or see the Tutor docs
  for changing ports.
- **Studio returns a redirect (302):** that is normal when you are not logged in.

## Warnings

- **Never run `tutor local dc down -v`** or `docker system prune --volumes`
  unless you want to delete data.
- Never commit `tutor-root/`.
- The admin password is yours. Do not reuse a real password for this local
  study site.

## Source-only option (no containers)

The architecture notes were written by reading the source, so you can study
Open edX without running it. This clones only the Teak release and skips history
(about 200 MB):

```bash
cd ~/lms/openedx
git clone --depth 1 -b release/teak.3 https://github.com/openedx/edx-platform.git
```

Useful starting points: `lms/envs/common.py`, `xmodule/modulestore/split_mongo/split.py`,
`common/djangoapps/student/models/course_enrollment.py`,
`lms/djangoapps/courseware/access.py`. See `architecture-notes/openedx/`.

Note that the **running** system comes from Docker images Tutor downloads. The
source clone is only for reading and is not what is running.
