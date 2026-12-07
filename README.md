# time-tracker

**Live page:** https://linnzawwin.github.io/time-tracker/

A single static page (`web/index.html`) for entering Time Entry records into an existing Dataverse table. Same approach as the finance-tracker web page: plain HTML and JavaScript, sign-in with OAuth 2.0 authorisation code + PKCE, calls to the Dataverse Web API, deployed to GitHub Pages.

## What the page does

- **Activity, Start time, End time, Duration** fields. End time defaults to now when the page opens and after each save, so you can log an earlier entry and then the next one up to now.
- **Start time** is filled from the End time of the latest entry (or now, if there are no entries).
- Typing an **End time** calculates the **Duration**. Typing a **Duration** calculates the **End time**. Changing the Start time keeps whichever of the two you set last and recalculates the other.
- Duration accepts `45` (minutes), `1:30`, `1h 30m`, `1.5h`, `90m`.
- **Now** button sets End time to the current time.
- Recent entries (last 50) grouped by day with a daily total. Click one to edit or delete it.
- **Activity** is a plain text box in the page itself (owner, 2026-12-07), so it can be typed in as soon as the page opens; suggestions come from recent entries once they load. The column must be a text column.
- Date and Time columns with *User Local* and *Time Zone Independent* behaviour are both handled.
- **Loading** (owner, 2026-12-07): the form shows at once (Activity is always ready), from the schema and last end time cached in the browser; Create, Delete, Refresh and Load more stay disabled until the fresh data is in. Anything typed meanwhile is kept.
- **Expired session**: the page renews the sign-in in the background (refresh token, then Microsoft sign-in in a hidden frame with `prompt=none`), so a save after a long break goes through without leaving the page. Only when that fails (the Microsoft session has ended, or the browser blocks the frame's cookies, as Safari does) does it go to the Microsoft sign-in page; a new entry being typed is kept and put back afterwards. Returning to the tab renews an expired token straight away.

## Set up

1. **App registration** (Microsoft Entra admin centre > App registrations > New registration)
   - Platform: **Single-page application**. Redirect URI: the Pages URL, e.g. `https://<user>.github.io/time-tracker/` (the exact value is shown in the page's Settings panel). Add `http://localhost:8000/` too if you want to test locally.
   - API permissions: **Dynamics CRM > user_impersonation** (delegated).
2. **GitHub Pages**: repository Settings > Pages > Source: **GitHub Actions**. Pushing changes under `web/` to `main` deploys the page.
3. Open the page, go to **Settings**, enter:
   - Dataverse URL, Tenant ID, App (client) ID

The table and columns are fixed in `web/index.html` (`SCHEMA`): `lzw_timetrackingentry` with `subject` (Activity), `actualstart`, `actualend`, `actualdurationminutes` (minutes). Category (`lzw_category`) is supported in code but hidden for now (`colCategory: ""`).

Settings and tokens are kept in the browser's localStorage only. Do not commit the Dataverse URL, tenant ID or client ID to this repository.

## Run locally

```
cd web && python3 -m http.server 8000
```
