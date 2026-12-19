# iPhone Widget

A [Scriptable](https://scriptable.app) script that shows your tax summary on the home screen. It adapts to small, medium and large widget sizes.

| Size | Shows |
|---|---|
| Small | Net profit, mileage deduction, estimated tax, quarterly status |
| Medium | Income, expenses, mileage deduction, net profit, estimated tax, quarterly status |
| Large | Full breakdown: income, expenses, mileage, net profit, SE / federal / state tax, total, quarterly status |

The widget is read-only. It shows totals, never individual entries.

## Setup

1. Make sure `WIDGET_API_KEY` is set in your `.env` and the container was recreated (see [[Configuration]]).
2. Test the endpoint from your server:
   ```
   curl "http://127.0.0.1:3010/api/widget/summary?key=YOUR_KEY"
   ```
   You should get JSON with your totals. `{"error":"Invalid or missing widget API key"}` means the container hasn't picked up the key yet.
3. Install **Scriptable** from the App Store.
4. In Scriptable, tap **+** and paste the script from the repository (`ios-app/scriptable-widget.js`).
5. Edit the three settings at the top:
   ```js
   const API_URL = "https://sidejobs.example.com";   // no trailing slash
   const WIDGET_KEY = "your WIDGET_API_KEY value";
   const JOB_ID = "all";                              // or a numeric job id
   ```
6. Tap play to preview. Then long-press the home screen, add a **Scriptable** widget in any size, tap it, and choose your script.

## Showing a single job

Set `JOB_ID` to the job's number instead of `"all"`. List the jobs and their ids while logged in at `/api/jobs` (see [[API Reference]]).

## Refresh timing

iOS decides when widgets refresh, usually every 15 minutes or more. The widget will not update the instant you add an entry.

## Security

- Anyone with the key can read your **totals** (not entries or receipts). Treat it like a password.
- The key is stored inside the Scriptable script and sent in the URL, so only ever use an **HTTPS** address.
- To revoke it, change `WIDGET_API_KEY` in `.env`, recreate the container, and update the script.
