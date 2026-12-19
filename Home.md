# Side Job Tracker

A self-hosted web app for tracking **income, expenses, mileage and receipts** across multiple side jobs (delivery, rideshare, pet care, and so on), with a running self-employment tax estimate.

There is no bank linking, no subscription and no third-party service. It runs in one Docker container on your own server and keeps everything in a SQLite file and an uploads folder.

## What it does

- **One tab per job**, plus an **All Jobs** tab that combines them. Add a new job any time with the **+** tab.
- **Income, expense and mileage entries**, each with an optional receipt photo or PDF.
- **Live tax estimate**: self-employment tax, federal, state, and a plain-language note on whether quarterly payments are likely needed. See [[Tax Estimates]].
- **Two PDF exports**: a full transaction and tax report, and one PDF containing every receipt image.
- **Light and dark mode**, and a layout that works on phones.
- **Optional iPhone widget** using the free Scriptable app. See [[iPhone Widget]].

## How it fits together

```
Browser / iPhone widget
        |  HTTPS
  Reverse proxy (Apache or Nginx)
        |  127.0.0.1:3010
  Docker container (Node + Express)
        |
  data/rover.db   +   uploads/
```

## Start here

| If you want to... | Read |
|---|---|
| Install it for the first time | [[Installation]] |
| Change tax rates, mileage rate or secrets | [[Configuration]] |
| Put it on a domain with HTTPS | [[Reverse Proxy and HTTPS]] |
| Learn the day-to-day workflow | [[Using the App]] |
| Understand how the tax numbers are calculated | [[Tax Estimates]] |
| Add a home screen widget | [[iPhone Widget]] |
| Update the app or back up your data | [[Updating and Backups]] |
| Fix something that broke | [[Troubleshooting]] |
| Call the API directly | [[API Reference]] |

## Limits to know up front

- **Single user.** There is one password. Everyone who knows it sees all the data.
- **Estimates only.** The tax figures use flat rates you configure. They are not tax advice. Check them against current IRS guidance or a tax professional.
- **Entries can't be edited.** Delete an entry and add it again.
- **The state tax label says "Michigan"** in the dashboard and PDF. The rate is configurable but the label is not. See [[Configuration]].

See also `SECURITY.md` in the repository for how to report a vulnerability.
