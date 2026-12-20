# How to set up the Configuration

All settings live in the `.env` file in the project folder. The file is listed in `.gitignore`, so it is never committed.

## Settings

| Variable | Default | What it does |
|---|---|---|
| `APP_PASSWORD_HASH` | none | bcrypt hash of the login password. Generate it with `hash-password.js` (see [[Installation]]). The app refuses logins if this is empty. |
| `SESSION_SECRET` | `dev-secret-change-me` | Signs login session cookies. Use a long random string. |
| `PORT` | `3000` | Port inside the container. Leave it alone unless you also change `docker-compose.yml`. |
| `WIDGET_API_KEY` | none | Key the [[iPhone Widget]] sends. If unset, the widget endpoint rejects every request. |
| `SE_TAX_RATE` | `0.153` | Self-employment tax rate (15.3%). |
| `SE_TAXABLE_FRACTION` | `0.9235` | Share of net profit that self-employment tax applies to. |
| `FEDERAL_RATE` | `0.12` | Flat federal income tax rate used for the estimate. Set it to your marginal bracket. |
| `STATE_RATE` | `0.0425` | Flat state income tax rate used for the estimate. |
| `MILEAGE_RATE` | `0.76` | Dollars per business mile. |

## Applying changes

`docker compose restart` does **not** reload `.env`. Recreate the container instead:

```
docker compose up -d --force-recreate
```

## Things to know

**The mileage rate is global.** Mileage deductions are calculated on the fly from miles and the current `MILEAGE_RATE`. If you change the rate, the deduction for *past* entries changes too. The IRS standard mileage rate is set per year, so export your previous year's report (see [[Using the App]]) before you change the rate for a new year.

**The state label is fixed.** `STATE_RATE` is configurable, but the dashboard and PDF report say "Michigan". If you live elsewhere, edit the label in `public/index.html` (search for `Michigan`) and `server.js` (search for `Michigan State Tax`), then rebuild.

**Rates are estimates.** See [[Tax Estimates]] for what the numbers do and don't include.

## Changing your password

1. Generate a new hash:
   ```
   docker compose run --rm rover-tracker node hash-password.js "new-password"
   ```
2. Replace the `APP_PASSWORD_HASH=` line in `.env`.
3. Recreate the container:
   ```
   docker compose up -d --force-recreate
   ```

## Rotating secrets

If you think a secret has leaked, change the relevant value in `.env` and recreate the container.

- New `SESSION_SECRET`: logs everyone out.
- New `WIDGET_API_KEY`: the widget stops working until you update the key in the Scriptable script.
- New `APP_PASSWORD_HASH`: the old password stops working.
