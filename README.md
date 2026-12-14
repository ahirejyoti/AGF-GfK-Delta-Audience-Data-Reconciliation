# AGF · GfK Delta — Audience Data Reconciliation

A browser-based tool that compares **two days of GfK audience data** and instantly reports
what changed, which programs drove the change, and which channel is responsible — replacing
a ~40-minute manual comparison with a ~10-minute automated one.

Built for the **Audience Measurement (Non-Tech)** hackathon track.

---

## What it does (in one line)

Drop in *yesterday's* and *today's* export → it removes duplicates, matches every record,
computes the difference, and names the single biggest mover and its channel.

---

## How to run it (VSCode, local, no installation)

You do **not** need Node, Python, npm, or a server. It runs entirely in your browser.

### Option A — the one-click way
1. Open the `agf-gfk-delta` folder in **VSCode** (`File → Open Folder…`).
2. Right-click `index.html` in the file list.
3. If you have the **Live Server** extension: choose **"Open with Live Server"**.
   Otherwise: choose **"Reveal in File Explorer"**, then double-click `index.html`
   to open it in your default browser.

### Option B — Live Server (recommended for the demo)
1. In VSCode, install the extension **"Live Server"** (by Ritwick Dey) from the Extensions panel.
2. Open `index.html`, then click **"Go Live"** in the bottom-right status bar.
3. Your browser opens at `http://127.0.0.1:5500/index.html`.

Live Server is nicer because it auto-refreshes when you edit, and it guarantees the Excel
library loads correctly.

### First thing to try
Click **"Load sample data"** on the page. It loads a realistic two-day dataset so you can
see the whole flow immediately, without hunting for files.

---

## Using it with your real GfK data

1. Export both days from Spotfire as **CSV** or **Excel** (`.xlsx`).
2. Drop the earlier file into **Previous day**, the newer file into **Current day**.
3. The tool auto-detects your columns. On the **Confirm what to compare** panel you can adjust:
   - **Metric to compare** — the number that matters (e.g. `Viewers_000`, `Reichweite`, `Rating`).
   - **Channel column** — used to attribute the change to a channel/`Sender`.
   - **Match rows by** — the columns that define a record's identity (e.g. Channel + Program + Daypart).
     Date columns are auto-excluded here, because the date differs between the two days on purpose.
4. Click **Run analysis**, then **Download report (CSV)** to keep the result.

Everything happens **on your machine** — no data is uploaded anywhere.

---

## Folder structure

```
agf-gfk-delta/
├── index.html                        ← the whole app (open this)
├── lib/
│   └── xlsx.full.min.js              ← Excel reader, bundled locally (works offline)
├── sample-data/
│   ├── previous-day.csv              ← sample "yesterday"
│   ├── current-day.csv               ← sample "today"
│   └── current-day-excel-example.xlsx← same data as .xlsx, to demo Excel support
├── README.md                         ← this file
└── PRESENTATION.md                   ← the script + talking points for the judges
```

`index.html` is self-contained (its CSS and JavaScript are inside the file). The only external
piece is the Excel reader in `lib/`, which is loaded from disk — no internet required.

---

## The analysis, precisely

For the chosen **metric** `M`, matching rows by the chosen **key**:

1. **Deduplicate** — identical rows within each file are dropped once (counted and reported).
2. **Aggregate by key** — rows sharing a key are summed, so each record is unique.
3. **Delta per record** — `Δ = today(M) − yesterday(M)`.
   - In both days → `changed` (or `unchanged` if Δ = 0)
   - Only today → `added` (a new record)
   - Only yesterday → `removed` (a dropped record)
4. **Net change** = `Σ Δ` = today's total − yesterday's total.
5. **Total movement** = `Σ |Δ|` = the size of all churn (so gains and losses don't cancel out).
6. **Top contributors** = records ranked by `|Δ|`; each one's **share** = `|Δ| ÷ total movement`.
7. **By channel** = Δ summed per channel; the channel with the largest movement is the driver.

---

## A note on the success-metric slide

Your brief lists *"Report time 40 Min → 10 Min (25% Reductions)"*. Double-check that wording
before the presentation: going from 40 to 10 minutes is a **75% reduction** in time (30 minutes
saved ÷ 40). "25%" is what's *left* — the new time is 25% *of* the old time. Judges may notice,
so the app shows **"75% less time"**, which is the stronger, correct number.
Error rate 2% → 1% is a **50% reduction** (halved). Both are good numbers — just label them right.

---

## Troubleshooting

- **Excel file won't load** → make sure you opened the app from inside the project folder
  (so `lib/xlsx.full.min.js` is reachable). CSV always works regardless.
- **Fonts look plain** → the page uses two web fonts and falls back to clean system fonts when
  offline. It's cosmetic; everything still works.
- **Nothing matches between the two days** → your key probably includes a Date/ID column that
  differs every day. Un-tick it in **Match rows by**.
