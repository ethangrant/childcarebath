# Local development environment

This folder holds everything the local WordPress stack needs that **isn't**
theme source code: the database export, third-party plugins, and uploads.
None of it is tracked in git (see `.gitignore`) — it's a snapshot of
production, pulled down as needed, not something we version here.

Full write-up of why it's split this way: see the "Git & repo scope"
section of `~/Documents/childcarebath-local-dev-and-git-plan-*.md` on
Ethan's machine.

## One-time setup

From the repo root:

```bash
mkdir -p local-dev/db-import local-dev/wp-content/{plugins,uploads,mu-plugins}

# 1. Drop in the DB export (must be here BEFORE first `docker compose up`,
#    since MariaDB only auto-imports on an empty data volume)
cp ~/Downloads/u145763408_v3xlE.sql local-dev/db-import/

# 2. Pull plugins/uploads/mu-plugins out of the full-site zip
unzip ~/Downloads/public_html.zip \
  "wp-content/plugins/*" "wp-content/uploads/*" "wp-content/mu-plugins/*" \
  -d /tmp/childcarebath-extract

rsync -a /tmp/childcarebath-extract/wp-content/plugins/    local-dev/wp-content/plugins/
rsync -a /tmp/childcarebath-extract/wp-content/uploads/    local-dev/wp-content/uploads/
rsync -a /tmp/childcarebath-extract/wp-content/mu-plugins/ local-dev/wp-content/mu-plugins/
rm -rf /tmp/childcarebath-extract

# 3. Bring the stack up
docker compose up -d

# 4. Point the DB's stored URLs at localhost instead of production
#    (wait ~10s after step 3 for MariaDB's first-boot import to finish first)
#
#    Do NOT add --precise here: it forces PHP-based matching on every
#    column and silently finds 0 matches on this WP-CLI/PHP combo (tested
#    on WP-CLI 2.7.1 / PHP 7.4.33) even when the string is definitely
#    there. Plain SQL matching (the default) works correctly.
docker compose run --rm wpcli wp search-replace \
  'http://childcarebath.co.uk' 'http://localhost:8090' --all-tables --report-changed-only

# 4b. siteurl/home specifically don't get touched by search-replace on this
#     WP-CLI build either way (same underlying quirk) — set them directly:
docker compose run --rm wpcli wp option update siteurl 'http://localhost:8090'
docker compose run --rm wpcli wp option update home 'http://localhost:8090'
```

Then visit **http://localhost:8090**. Admin login is whatever's in the
production DB export (i.e. real WP admin credentials — same caution as
handling any other prod data dump).

## Day to day

- `docker compose up -d` / `docker compose down` — start/stop the stack.
  The DB persists in the `childcarebath_db_data` volume between restarts.
- `docker compose run --rm wpcli wp <command>` — any WP-CLI command.
- Theme edits: just edit files in the repo root as normal — they're
  live-mounted into the container, no rebuild/copy step.
- **Refreshing from a newer production export:** `docker compose down -v`
  (this deletes the local DB volume — that's what forces MariaDB to
  re-import on next boot), drop the new `.sql` into `local-dev/db-import/`,
  replace the old one, then repeat steps 3–4 above.

## What's deliberately NOT here

- **`wp-config.php` / DB credentials** — the compose file supplies its own
  local-only credentials via environment variables; we never copy
  production's `wp-config.php` in (it has live secrets/salts in it).
- **The production `.sql` export and `wp-content/uploads`** once you're
  done with them — these contain real personal data (parent/enquiry form
  submissions, uploaded images). Delete `local-dev/db-import/*.sql` and
  wipe the container/volumes (`docker compose down -v`) when you're not
  actively using the local environment, rather than leaving a live copy
  of production personal data sitting on a laptop indefinitely.
