# CLAUDE.md

## Deployment

- The live web app is served from the `main` branch. A change is only live once it is on `main`.
- After committing finished work on a working branch, also push it to `main` (fast-forward, e.g. `git push origin HEAD:main`) so it goes live. No separate confirmation is needed for this.
- **Wait for the web deployment** (owner, 2026-12-05). After a change under `web/` or to `.github/workflows/pages.yml`
  reaches `main`, the work is not done until the "Deploy web page" run for that commit succeeds. Find it with
  `gh api "repos/LinnZawWin/time-tracker/actions/runs?branch=main&per_page=5"` (match `head_sha`) and poll every 15 seconds (in a cloud
  session a background Bash until-loop, not a foreground `sleep`). When it fails, read the job log. A failure on GitHub's
  side ("Deployment failed, try again later", "No artifacts named github-pages", "Multiple artifacts named github-pages",
  a timeout) is retried with a **fresh run**:
  `gh api -X POST repos/LinnZawWin/time-tracker/actions/workflows/pages.yml/dispatches -f ref=main`, then wait for that run.
  Never "re-run failed jobs": the rerun also sees the first attempt's artifact and fails with "Multiple artifacts".
  Retry up to **3** fresh runs, about a minute apart. Stop and report the error with the run links when all 3 fail or
  the failure is in the page or the workflow itself (checkout or upload step). Report how many retries it took.

## Dataverse access

- The page's table is `lzw_timetrackingentry` (see README). Do not commit the Dataverse URL, tenant ID, client ID,
  tokens or token caches.
- Tools: the Dataverse Python SDK, Web API, PAC CLI, Azure CLI and the Dataverse CLI (`dataverse`). In a cloud session
  the environment's setup script installs `pac`, `az` and `dataverse` (check with `which az pac dataverse`).
  `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET` and `DATAVERSE_URL` come from the environment and sign in
  as the application user "Power Platform Dev Automation". Never print or commit them.
- Do not use or register the Dataverse MCP server, including `dataverse mcp`: its tool calls are billed in Copilot
  Credits.
- **Dataverse CLI**: sign in once per container with
  `dataverse auth create --name dev --applicationId "$AZURE_CLIENT_ID" --clientSecret "$AZURE_CLIENT_SECRET" --tenant "$AZURE_TENANT_ID" --environment "$DATAVERSE_URL" --accept-cleartext-caching`
  (check with `dataverse auth who`). Use it for one-off lookups and single edits (`data count`, `data get`, a small
  `data query`, `data update` of one row): measured on 2026-12-06 at about 1.5 to 2.5 seconds against about 4 seconds
  for a Python script. Use a Python script for loops, more than a few writes, JSON rewriting, schema changes and lists
  of more than about 20 rows: the CLI's tables add the ID column and `--json` adds OData annotations (about 5 times the
  output of a script that prints only the needed fields). Keep `--select` narrow and use `--top`.
