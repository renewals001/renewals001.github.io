# Renewals & Reminders

A calendar for remembering when things are due: servicing, renewals, licences, subscriptions.
It works on a PC and on an iPhone, and the two stay in sync.

**Open it:** https://renewals001.github.io

---

## Part 1 – Using the app

### The calendar

- Each item sits on its due date.
- Colours:
  - **Red** – overdue
  - **Orange** – due soon (inside its "warn me" period)
  - **Green** – upcoming
  - **Grey, crossed out** – done
- **‹ Prev / Next ›** change the month, and **Today** jumps back to this month.

### Adding an item

- Click **+ Add item**, or click any empty day on the calendar to add something on that date.
- Fill in what it is, the due date and how early to warn you. Vendor, cost and notes are optional.
- **How often?** starts at *Only once*. If you pick a repeat, it is only a suggestion for the next
  date when you mark the item done. You can always change that date.
- The **Quick start** buttons fill in common items, such as aircon servicing or a domain renewal.

### Looking at an item

Click an item on the calendar and its details open on the right. On a phone they appear below the calendar.

- **Notes** are read-only, so they cannot be wiped by accident. Press **✏ Edit notes**, change them,
  then press **Save notes**. **Cancel** throws your changes away.
- **✏ Edit / change date** changes anything about the item, including its date. Changing one date
  never moves any other date.
- **✕ Close** hides the details.

### Marking something done

1. Click the item.
2. Tick **"Yes, this has been done"**. The **Mark done** button stays grey until you tick it.
3. Press **✓ Mark done**, check the date it was done, and pick the next due date.
   Leave the next date blank if the item will not come up again.

The done entry stays on the calendar, crossed out, on the date it was due. The next date shows up as a new entry.
If you mark something done by mistake, click the crossed-out entry and press **↶ Undo done**.

### KIV (keep in view)

The **📝 KIV** tab is for things with no date yet. They do not show on the calendar.

- Type in the box and press **+ Add**, or the Enter key.
- **✏ Edit** changes the text or notes, or deletes the entry.
- **📅 Put on calendar** opens the add form with the details already filled in. Pick a date and
  save, and the entry moves onto the calendar. If you cancel, it stays in KIV.

### All items

The **☰ All items** tab shows everything as a list. You can search it, filter by category, or press the
Overdue / Due soon / All good boxes to see only those items.

### What not to put in notes

**Never put passwords, bank details or client details in the notes.** Dates, vendor names,
phone numbers and contract details are fine.

---

## Part 2 – Sync between devices

Your items are saved on each device **and** in a private GitHub repository, `renewals001/data`.
That repository is private, so only you can see it. This repository, the app, is public, but it contains
only the program and none of your data.

Saving happens automatically a few seconds after each change. The latest copy is fetched whenever
you open the app or switch back to it. You never need to push anything for your data to sync.

The button at the top right shows the sync status:

| It says | Meaning |
| --- | --- |
| ☁ Synced 3:41 pm | All good |
| ☁ Syncing… | Saving or fetching right now |
| ⚠ Offline – will sync later | No internet. Changes are safe on this device and will sync later |
| ⚠ Sync key not working | The key has expired or been cancelled. See "Renewing the key" below |

If both devices change different items, both changes are kept. If both change the **same** item,
the newer change wins.

### The sync key

Each device needs the key (a GitHub token) pasted in once. To make one on github.com:

1. Profile picture → **Settings** → **Developer settings** → **Personal access tokens** →
   **Fine-grained tokens** → **Generate new token**
2. **Resource owner:** renewals001
3. **Expiration:** 1 year
4. **Repository access:** Only select repositories → **data**
5. **Permissions** → Repository permissions → **Contents: Read and write**
6. **Generate token**, then copy it. It starts with `github_pat_`.
   Keep a copy somewhere safe, because GitHub only shows it once.

If it says *pending approval*: github.com/renewals001 → Settings → Personal access tokens →
Pending requests → approve.

### Setting up a new device

- **PC:** open https://renewals001.github.io, press **☁ Set up sync**, paste the key, then **Connect**.
- **iPhone:**
  1. Open the link in **Safari**.
  2. Tap Share → **Add to Home Screen**.
  3. Open the app from the home-screen icon, tap **☁ Set up sync** and paste the key.
  - Always open it from the icon, not from Safari. That keeps its storage separate and stops iOS clearing it.

A new device starts empty and then fills itself from your private storage. It never wipes what's already there.

### Renewing the key (about once a year)

1. Make a new key (steps above).
2. On each device: **☁** button → **Disconnect this device** → **☁ Set up sync** → paste the new key.

Disconnecting does not delete anything.

### Lost or stolen phone

On github.com: Settings → Developer settings → Personal access tokens → Fine-grained tokens →
open **Reminders sync** → **Delete**. The phone is locked out straight away. Then make a new key
for your other devices.

### Backups

- **⬇ Save backup file** (bottom of the page) downloads everything as a file.
  **⬆ Restore from backup** puts a backup back. Restoring **replaces** your current list on every synced device.
- GitHub also keeps every saved version of your data in the private `data` repository (its commit
  history), so an older copy can always be recovered from there.

---

## Part 3 – Updating the app

The whole app is one file, `index.html`. The local copy is in `D:\Githubrepos\renewals001`.

1. Make the change to `index.html`. Asking Claude is the easiest way.
2. In **GitHub Desktop**, choose the **renewals001** repository, write a short summary, then press
   **Commit to main** and then **Push origin**.
3. GitHub Pages updates the live app within 1–2 minutes.
4. On the iPhone, fully close the app (swipe it away) and open it again to get the new version.

Rules for changes:

- **Never rename the storage names** in the code: `renewals_v1` (your items) and `renewals_sync_token` (the key).
  Renaming them makes each device look empty. The data would still be in the private storage, but it's an
  unnecessary scare.
- **Never put real items, notes or the key in this repository.** It is public.
- **Keep names neutral.** No company names in the code, the title, repository names or folder names.
- The page lock at the top of `index.html` (the `Content-Security-Policy` line) only lets the app talk to
  `api.github.com`. Do not loosen it or add scripts from other websites.

Other files:

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.json` | Name and icon for "Add to Home Screen" |
| `icon-180.png`, `icon-512.png` | Home-screen icon |
| `README.md` | This guide |
