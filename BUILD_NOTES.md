# Build notes

## State of `index.html` (done)

- Single self-contained file: HTML + CSS + JS. No framework, no build step, no backend.
- All identifying details removed. No email, phone, company name, or customer data in source.
- Four tabs of behaviour live in three UI tabs: Add Entry, Entries (review + edit), Send.
- Fields per entry: date (weekday shown, full uppercase, next to label), employee, customer,
  job/PO (optional), billable hours, working hours (shown only for the second employee),
  description, notes (optional).
- Entries persist in `localStorage` under key `timesheet_entries`. Saved on every add/edit/delete,
  loaded on init, cleared on send and on manual clear.
- Entries render grouped by date then employee, with billable (and working, for the 2nd employee)
  subtotals. Sort order: date asc, employee asc, then insertion order.
- Send builds a plain-text batch: header `Timesheet` + `Sent: YYYY-MM-DD`, then one 8-field
  pipe-delimited line per entry (`date | employee | billable | working | customer | jobpo |
  description | notes`). Opens Mail via `mailto:` or Messages via `sms:`.
- **Recipient prompt-and-remember (done):** email and phone are NOT in source. On first Send,
  `ensureEmail()` / `ensureSms()` prompt for the value and store it in `localStorage` under
  `timesheet_settings`. Subsequent sends use the stored value. Send is cancel-safe: if the user
  dismisses the prompt, entries are NOT cleared.
- Settings object shape already in code:
  `{ email:'', sms:'', name1:'Joe', name2:'Jakub' }` under key `timesheet_settings`.

## What's left (the task for Claude Code)

Make the two employee names editable and remembered, the same way email/phone already are.
Right now the names `Joe` and `Jakub` are hardcoded in two `<select>` dropdowns and referenced by
the string `'Jakub'` in the working-hours logic. The settings object already carries `name1` and
`name2` — wire the UI to them.

### Requirements

1. **Populate both dropdowns from settings.** The main form `#employee` select (around line 512)
   and the edit-form select (search `edit-emp-`) must render their two options from
   `settings.name1` and `settings.name2` instead of the literal `Joe` / `Jakub`.

2. **Rebind the working-hours rule to slot 2, not the literal name.** Every place that currently
   checks `employee === 'Jakub'` or `e.employee === 'Jakub'` must instead check against
   `settings.name2`. These gate: whether the Working field shows, whether the hours row is 1 or 2
   columns, whether `working` is saved, and whether the working badge/subtotal shows. Search the
   file for `Jakub` — there should be ~6 references across `toggleWorking`, `addEntry`, `saveEdit`,
   `renderEntries`, and `toggleEditWorking`. Replace the literal with `settings.name2`.

3. **Add a Settings surface.** Smallest acceptable version: a small "Settings" link or gear on the
   Send tab that opens a simple view (or uses `prompt()` like the recipient does) to edit both
   names, the email, and the phone, then saves via `saveSettings(settings)` and re-renders. A full
   Settings tab is fine too if cleaner, but don't add a fourth top tab if it crowds the bar on a
   phone — a link/gear that reveals an inline panel is preferred.

4. **Handle a name change against existing entries.** Entries store the employee name as a string.
   If the user renames slot 2 while entries exist, decide and implement ONE behaviour, then note it
   in a code comment: either (a) leave existing entries with the old string (simplest, acceptable),
   or (b) offer to update matching entries to the new name. Do NOT silently corrupt the
   working-hours logic — if you keep old strings, make sure the `=== settings.name2` checks still
   behave for already-saved entries (they will only match the current slot-2 name, which is the
   intended behaviour: renaming changes who is "slot 2" going forward).

5. **Keep it deterministic and dependency-free.** No new libraries, no build tooling, no network
   calls, no AI at runtime. It must remain a single `index.html` that opens by double-click and
   deploys to GitHub Pages unchanged.

### Constraints (do not break these)

- Inputs stay at 16px font (prevents iOS zoom on focus).
- No `localStorage` key renames — keep `timesheet_entries` and `timesheet_settings`.
- Send must stay cancel-safe (don't clear entries unless a recipient is confirmed).
- Output format must stay exactly 8 pipe-delimited fields with the 2-line header. A downstream
  Power Query transform depends on it: skip 2 header lines, read 8 columns.
- Date parsing uses a local-date constructor (`new Date(y, m-1, d)`), not `new Date(string)` —
  don't reintroduce the UTC off-by-one.

### Verify before done

- `node --check` on the extracted script passes.
- Rename slot 2 in settings → the Working field now follows the new name, not "Jakub".
- Add entries, close and reopen from home screen → entries and settings persist.
- Send with no stored email → prompts, remembers, second send doesn't prompt.
- Cancel the send prompt → entries remain.
- Grep the file for `Jakub` and `Joe` as string literals in logic → only in `DEFAULT_SETTINGS`.
