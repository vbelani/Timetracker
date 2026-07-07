# Timesheet form

A single-file phone web app for logging billable hours. One person fills entries on their
phone, taps Send, and the batch arrives as a plain-text email (or SMS) to a recipient the
sender enters once and the app remembers on that device.

No backend. No framework. No client data in the source. Everything runs in the browser and
persists in `localStorage` on the sender's phone. The email/phone/names are entered on first
use and stored on the device only, so the published source stays free of identifying details.

## Files

- `index.html` — the entire app (HTML + CSS + JS in one file). This is what gets deployed.
- `README.md` — this file.
- `BUILD_NOTES.md` — what's done, what's left, and the spec for the remaining work.
- `.nojekyll` — tells GitHub Pages to serve the file as-is (no Jekyll processing).

## What the form captures

Per entry: date (with weekday shown), employee, customer, job/PO (optional), billable hours,
working hours (second employee only), description, notes (optional). Entries group by date then
employee in the review tab, with hour subtotals. Send produces this format:

```
Timesheet
Sent: 2026-06-20
2026-06-18 | Name | 6.5 | 8 | Customer | PO-123 | Description | Notes
```

Header is two lines, then 8 pipe-delimited fields. Working hours is blank for the first
employee. Job/PO and notes are blank when not entered.

## Deploy to GitHub Pages

1. Create a new **public** repo (Pages needs public on the free tier).
2. Add `index.html` and `.nojekyll` to the repo root. Commit.
3. Repo Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)`.
   Save.
4. Wait ~1 minute. Pages gives you a URL like `https://<user>.github.io/<repo>/`.
5. Open that URL on the phone in **Safari**, then Share → **Add to Home Screen**.

**Note on public hosting:** the source is world-readable on GitHub Pages free. That's fine here
because the file contains no email, phone, names beyond defaults, or customer data. The recipient
address is entered by the sender at runtime and stored only on their device.

## Using it on the phone

Open from the home-screen icon (not as a loose file). Add entries, then on the Send tab tap
Send email. First time, it asks for the recipient address and remembers it. Mail opens with the
batch pre-filled; tap Send in Mail. The batch clears from the app once Send is tapped.

## localStorage caveat

Entries and settings persist on the device, but iOS can evict `localStorage` after ~7 days of
not opening the app, and clearing Safari website data wipes it. So: send at the end of each work
session rather than banking entries for weeks. Once emailed, the record is safe. A wiped recipient
address just means re-entering it once.
