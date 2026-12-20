# API Reference Information

The web interface is a thin layer over a small JSON API. You can call it yourself, for example from scripts.

## Authentication

Most endpoints need a login session cookie:

```
curl -c cookies.txt -X POST https://sidejobs.example.com/api/login \
  -H "Content-Type: application/json" \
  -d '{"password":"your-password"}'

curl -b cookies.txt https://sidejobs.example.com/api/jobs
```

Unauthenticated requests to protected endpoints return `401 {"error":"Not authenticated"}`.

The widget endpoint uses an API key instead of a session.

## Endpoints

### Session

| Method | Path | Notes |
|---|---|---|
| POST | `/api/login` | Body `{"password": "..."}`. Sets the session cookie. |
| POST | `/api/logout` | Ends the session. |
| GET | `/api/session` | `{"loggedIn": true/false}` |

### Jobs

| Method | Path | Notes |
|---|---|---|
| GET | `/api/jobs` | List jobs. |
| POST | `/api/jobs` | Body `{"name": "DoorDash"}`. Returns `409` if the name already exists. |
| DELETE | `/api/jobs/:id` | Deletes the job, its entries and its receipt files. The Rover job can't be deleted (`400`). |

### Entries

| Method | Path | Notes |
|---|---|---|
| GET | `/api/entries?job_id=` | `job_id` is a job id, or `all` (default). Newest first. |
| POST | `/api/entries` | `multipart/form-data`. Fields: `job_id`, `type` (`income`, `expense` or `mileage`), `entry_date` (`YYYY-MM-DD`), `description`, `amount`, `miles`, `category`, and optional file field `receipt`. |
| DELETE | `/api/entries/:id` | Also deletes the receipt file. |

Uploaded receipts are served, to logged-in users only, at `/uploads/<filename>`.

### Summary and exports

| Method | Path | Notes |
|---|---|---|
| GET | `/api/summary?job_id=&year=` | Totals and tax estimate. Both parameters are optional. |
| GET | `/api/export/transactions?job_id=&year=` | PDF report. |
| GET | `/api/export/receipts?job_id=&year=` | PDF of receipt images. |

Example `/api/summary` response (numbers are illustrative):

```json
{
  "income": 1000,
  "expenses": 100,
  "miles": 100,
  "mileageDeduction": 76,
  "netProfit": 824,
  "seTax": 116.43,
  "federalTax": 98.88,
  "stateTax": 35.02,
  "totalTax": 250.33,
  "quarterlyPayment": 62.58,
  "quarterlyRequired": false,
  "rates": {
    "seTaxRate": 0.153,
    "federalRate": 0.12,
    "stateRate": 0.0425,
    "mileageRate": 0.76
  }
}
```

### Widget

| Method | Path | Notes |
|---|---|---|
| GET | `/api/widget/summary?key=&job_id=&year=` | Same fields as `/api/summary` plus `jobLabel`. The key can also be sent in an `x-widget-key` header. Returns `401` if the key is missing or wrong. |

See [[iPhone Widget]].
