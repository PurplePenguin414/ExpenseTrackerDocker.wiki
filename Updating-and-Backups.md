# Where your data lives

| Path | Contents |
|---|---|
| `data/rover.db` | SQLite database: jobs and entries |
| `uploads/` | Receipt files |
| `.env` | Your password hash and secrets |

`data/` and `uploads/` are mounted into the container from the project folder. They are not inside the image, so rebuilding or recreating the container does not touch them. They are lost only if you delete those folders.

# Updating

```
cd /opt/side-job-tracker
git pull
docker compose build
docker compose up -d
```

Your entries and receipts are untouched. New versions migrate the database automatically on startup.

## Compose v1 (`docker-compose`)

Older Compose v1 releases can fail while recreating a container with `KeyError: 'ContainerConfig'`. The image built correctly; only the recreate step is broken. Work around it by removing the old container first:

```
docker compose build
docker ps -a | grep rover      # note the container name
docker rm -f <container name>
docker compose up -d
```

(With v1 the leftover container can have an odd name like `abc123_rover-tracker`, which is why you check first.) Upgrading to Compose v2 avoids this.

## If `git pull` refuses

If it says "untracked working tree files would be overwritten", you created those files by hand on the server. Move or delete the named files, then pull again.

# Backing up

Stop the app briefly so the database file is consistent, then archive the data:

```
cd /opt/side-job-tracker
docker compose stop
tar czf ~/side-job-backup-$(date +%F).tar.gz data uploads .env
docker compose start
```

The archive contains your password hash and secrets, so store it somewhere private.

Copy the archive off the server. A backup that lives only on the same machine won't help if the machine is lost.

# Restoring

```
cd /opt/side-job-tracker
docker compose stop
tar xzf ~/side-job-backup-YYYY-MM-DD.tar.gz
docker compose start
```

# Year-end habit

Before you change `MILEAGE_RATE` for a new year, export that year's report and receipts from the app (see [[Using the App]]) and keep the PDFs with your tax records.
