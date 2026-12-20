# Troubleshooting

First step for almost everything: look at the logs.

```
docker logs rover-tracker
```

A healthy start prints one line: `Rover Tracker running on port 3000`.

## `ENOENT: no such file or directory, stat '/app/public/login.html'`

The `public/` folder is missing from the built image. This typically happens when files were uploaded to GitHub through the web uploader, which can silently skip nested folders.

Check on the server:

```
ls -la public
```

If it's missing, restore `public/index.html`, `public/login.html` and `public/favicon.svg` from the repository, then **rebuild** (`docker compose build && docker compose up -d`). Adding files to the folder isn't enough on its own, because they are copied into the image at build time.

## `KeyError: 'ContainerConfig'`

A known Compose v1 bug when recreating containers. See [[Updating and Backups]].

## I changed `.env` but nothing changed

`docker compose restart` keeps the old environment. Use:

```
docker compose up -d --force-recreate
```

## The widget says "Invalid or missing widget API key"

The key in the script doesn't match `WIDGET_API_KEY`, or the container was restarted rather than recreated after you added the key. Recreate it as above and test with `curl` (see [[iPhone Widget]]).

## I can't log in

- Re-check that `APP_PASSWORD_HASH` was pasted as printed, with no quotes or spaces, and that the container was recreated afterwards.
- The login page only ever says "Incorrect password". If you're sure the password is right, `APP_PASSWORD_HASH` may be empty or malformed in `.env`.
- Generate a fresh hash and replace it (see [[Configuration]]).

## I keep getting logged out

Sessions are held in memory, so any container restart or rebuild logs you out. Sessions otherwise last 30 days.

## Receipt upload fails

Only JPG, JPEG, PNG, PDF, HEIC and WebP files are accepted, up to 10 MB. Behind Nginx, raise `client_max_body_size` (see [[Reverse Proxy and HTTPS]]).

## A receipt shows "could not be embedded" in the receipts PDF

Only JPG, PNG and WebP are embedded. PDFs and HEIC stay in `uploads/` (see [[Using the App]]).

## certbot fails

- Confirm the DNS record resolves to your server: `getent hosts your.domain`.
- If you use Cloudflare, switch the record to **DNS only** while issuing the certificate.
- Confirm port 80 is open on your firewall and the Apache or Nginx site is enabled.

## `dig: command not found`

Use `getent hosts your.domain` or `nslookup your.domain`, or install `dnsutils`.

## `docker-compose: command not found`

Your server has Compose v2. Use `docker compose` (with a space).

## The mileage deduction changed on old entries

The deduction is calculated from the current `MILEAGE_RATE`, so changing the rate changes past years too. See [[Configuration]].

## Still stuck

Open an issue on the repository. Never paste your `.env`, password hash, widget key or receipts into a public issue. For security problems, follow `SECURITY.md`.
