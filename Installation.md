# What you need

- A Linux server (a small VPS is plenty)
- Docker with Docker Compose
- Git
- A domain or subdomain, if you want to reach it from outside your network (see [[Reverse Proxy and HTTPS]])

Check which Compose you have:

```
docker compose version     # Compose v2 (no hyphen)
docker-compose version     # Compose v1 (with hyphen)
```

Every command below uses `docker compose`. If your server only has v1, use `docker-compose` instead.

# 1. Get the code

```
cd /opt
git clone https://github.com/PurplePenguin414/ExpenseTrackerDocker.git side-job-tracker
cd side-job-tracker
```

# 2. Create your `.env`

```
cp .env.example .env
```

# 3. Build the image

```
docker compose build
```

# 4. Generate a password hash

The app never stores your password in plain text. Pick a password and run:

```
docker compose run --rm rover-tracker node hash-password.js "your-password-here"
```

It prints a line like `APP_PASSWORD_HASH=$2a$10$...`. Copy the whole line.

# 5. Fill in `.env`

```
nano .env
```

- Replace the `APP_PASSWORD_HASH=` line with the one you just copied. No quotes, no spaces.
- Set `SESSION_SECRET` to a long random string.
- Set `WIDGET_API_KEY` to another long random string (only used by the [[iPhone Widget]], but set it anyway).

Quick way to make random strings:

```
openssl rand -hex 24
```

See [[Configuration]] for every setting.

# 6. Start it

```
docker compose up -d
```

# 7. Check that it's running

```
docker ps | grep rover-tracker
curl -I http://127.0.0.1:3010
```

You should see the container as "Up" and an HTTP response (a redirect to `/login.html` is normal). The port is bound to `127.0.0.1` only, so it is not reachable from the internet until you add a reverse proxy.

On first start the app creates `data/rover.db` and a default job tab called **Rover**.

# 8. Put it on the internet (optional)

Follow [[Reverse Proxy and HTTPS]].

# Upgrading from an older version

If you ran an earlier version without job tabs, no migration step is needed. On startup the app creates the Rover job and assigns all existing entries to it.
