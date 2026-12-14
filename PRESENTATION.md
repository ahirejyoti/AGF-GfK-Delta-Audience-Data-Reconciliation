# Presenting AGF · GfK Delta to the judges

A complete script. Aim for **4–5 minutes**: 1 min problem, 2–3 min live demo, 1 min impact.

---

## 1. The problem (say this first — ~45 seconds)

> "Every day, our team checks GfK audience data by hand. We download yesterday's and today's
> files from Spotfire, paste them side by side, apply formulas to spot the changes, clean the
> data, compare again, and then try to figure out which programme and which channel moved the
> numbers the most. It takes about **40 minutes per day**, and because it's manual, it's easy to
> miss a row or make a copy-paste error."

The old process, in their own steps, was **9 manual actions**. Keep this list on a slide:

1. Download data from Spotfire
2. Copy previous day + current day
3. Compare the two datasets
4. Apply manual formulas to detect changes
5. Clean the data
6. Compare again after cleaning
7. Identify the differences
8. Work out which changes drive the total difference
9. ≈ **40 minutes**

---

## 2. The solution (~30 seconds)

> "We built a tool that does the comparison automatically. You give it the two files; it gives
> you the answer in seconds. The same nine manual steps collapse into one automated pipeline,
> and the whole task drops from about **40 minutes to about 10** — most of the remaining time is
> just exporting and sanity-checking."

Point out the top of the screen: **~40 min → ~10 min, 75% less time**.

---

## 3. Live demo — click through it (2–3 minutes)

Have the app already open in the browser. Then narrate each step. **The numbers below are
what the sample data will show, so you can rehearse the exact figures.**

### Step 1 — Load
Click **"Load sample data"**.
> "Normally I'd drop in the two Spotfire exports — CSV or Excel. Here's a realistic two-day sample."

Both cards turn green: **19 rows** each.

### Step 2 — Confirm what to compare
> "The tool has already detected the columns. It's comparing **Viewers_000**, attributing changes to
> the **Channel** column, and matching each record by **Channel + Program + Daypart**. Notice it
> automatically left the **Date** column out of the matching — because the date is *supposed* to
> differ between the two days. That's exactly the kind of thing that's easy to get wrong by hand."

Click **Run analysis**.

### Step 3 — The automated pipeline
> "Watch the console. Each line here replaces one of the manual steps from before —
> deduplicate, match, compute the difference, rank the movers, attribute to a channel."

The six steps light up amber → green.

### Step 4 — Read the answer
Walk through the results, top to bottom:

- **Headline:** *"Total viewership is **up +4,335**, from 46,670 to 51,005, with 8,325 of total
  movement across records."*
- **Biggest mover (the amber card):** *"The single programme moving the needle most is **RTL's
  Bauer sucht Frau**, up **+2,300** — that's **28% of all the movement today** by itself."*
- **Top contributors chart:** *"Behind it: ProSieben's **The Voice of Germany**, a brand-new show
  at +2,100, and VOX's **Kitchen Impossible** at +1,350."*
- **By channel chart:** *"Summed up, **RTL** is the channel most associated with today's change."*
- **The stat cards:** *"16 records changed, 2 new programmes appeared, 2 dropped out, and it
  quietly removed 2 duplicate rows — the kind we'd miss in a manual copy-paste."*

### Step 5 — The table + export
> "Every record is here, searchable and sortable — click a status chip to see just the added or
> removed programmes. And I can export the whole comparison as a CSV to attach to the daily report."

Click a filter chip (e.g. **Added**), then **Download report (CSV)**.

---

## 4. Impact (~30 seconds)

| Metric | Before | After |
|---|---|---|
| Time per report | ~40 min | ~10 min (**75% less**) |
| Error rate (target) | 2% | 1% (**halved**) |
| Duplicate rows caught | manual, easy to miss | automatic |
| "Which channel drove it?" | manual detective work | answered instantly |

> "That's roughly **2.5 hours saved a week per analyst**, and the duplicate-catching alone
> removes a whole class of copy-paste error."

---

## 5. Where the AI tools fit (have an answer ready)

The brief names **Gemini** and **Glean**. Be honest that the core comparison is deterministic
maths (which is a *strength* — it's exact and auditable), and position AI as the layer on top:

- **Gemini** → turn the result into a written daily summary in plain language
  ("Viewers rose 4,335 today, led by RTL's *Bauer sucht Frau*…"), and let analysts **ask questions**
  of the data ("why did ProSieben move?").
- **Glean** → pull in **context** the raw numbers don't have: was there a big football match,
  a schedule change, a holiday? Glean can search internal docs and surface the likely *reason*
  behind the biggest mover.

This framing ("deterministic core + AI explanation layer") is credible and shows you know when
*not* to use AI.

---

## 6. Likely judge questions — and answers

**"Is our data safe? Does it upload anywhere?"**
No. It runs entirely in the browser, on the analyst's machine. No server, no upload — you can
literally run it with the network off.

**"What if the two files have different columns or formats?"**
It reads the columns from each file, takes the union, and lets you pick what to compare. It also
handles both CSV and Excel, and both English and German number formats (`1,234.5` and `1.234,5`).

**"How does it handle a programme that only exists on one day?"**
It flags it as **added** or **removed** and still counts its full value as a contribution to the
difference — so nothing is silently dropped.

**"Why not just use Excel formulas / Spotfire?"**
Those are the manual steps we're replacing. The point is one click instead of nine steps, with
duplicate-removal and channel-attribution built in so results are consistent every day.

**"Is the 25% number right?"**
Good catch — it's actually a **75%** reduction in time (40 → 10). We corrected it in the tool.

**"How would this go to production?"**
Point it at the Spotfire export folder (or its API) so the two files are pulled automatically,
schedule it to run each morning, and post the summary to the team — the analyst just reviews it.

---

## 7. One-line pitch (if you only get a sentence)

> "It turns a 40-minute manual data comparison into a 10-minute automated one, and it tells you —
> in seconds — exactly which programme and channel moved the numbers, with no duplicates and no
> copy-paste errors."
