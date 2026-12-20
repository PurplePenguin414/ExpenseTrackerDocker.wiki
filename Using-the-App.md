# Logging in

Open your URL and enter the password you set during [[Installation]]. Sessions last 30 days, but restarting the container logs everyone out because sessions are kept in memory.

# Job tabs

The bar at the top has:

- **All Jobs**: a combined, read-only view. Totals here are your real overall tax picture, because self-employment tax is figured on your combined income from all jobs. You can't add entries from this tab.
- **One tab per job**: its own entries, receipts, totals and exports.
- **+**: adds a new job. Type a name such as "DoorDash".
- **✕** on a tab: deletes that job and all of its entries and receipts, after a confirmation. This can't be undone.

The **Rover** tab exists on every install (it's the app's original job) and can't be deleted.

# Adding an entry

Open a job tab and fill in the **Add Entry** form:

| Type | Fill in | Counts as |
|---|---|---|
| Income | Amount | Money earned |
| Expense | Amount | A deductible cost |
| Mileage | Miles | Miles driven for the job. The dollar deduction is miles × your mileage rate |

Each entry also has a date, a description, a category, and an optional receipt.

**Receipts** can be JPG, PNG, WebP, HEIC or PDF, up to 10 MB.

**Mileage tip:** if you already track trips in an app such as Driversnote, add one entry per month or per period with the total business miles, rather than one entry per trip.

# Editing and deleting

There is no edit button. To fix a mistake, delete the entry (✕) and add it again. Deleting an entry also deletes its receipt file.

# Year filter

The dropdown in the Tax Estimate card limits the totals and exports to one tax year. "All years" combines everything.

# Reading the Tax Estimate card

Income, expenses, mileage deduction and net profit are on the top row. SE tax, federal, state and total estimated tax are below. A banner says whether quarterly payments are likely needed, and a small line shows the rates in use. How these are calculated is in [[Tax Estimates]].

# Exports

Both buttons respect the current tab and year filter.

**Export Report** downloads a PDF with the tax summary followed by every transaction.

**Export Receipts** downloads one PDF with one page per receipt, labelled with the date, description and amount.
- JPG, PNG and WebP receipts are embedded as images.
- PDF and HEIC receipts are **not** embedded. The page notes that the file couldn't be embedded, and the original stays in the `uploads/` folder. If you upload from an iPhone, a JPG is safer than HEIC.

# Dark mode

The moon/sun button switches themes. The choice is remembered per browser.

# On a phone

On narrow screens the entries table turns into stacked cards and the form switches to one column. The widget in [[iPhone Widget]] shows the totals on your home screen.
