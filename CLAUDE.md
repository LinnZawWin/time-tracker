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
