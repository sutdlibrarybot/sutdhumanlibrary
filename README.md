# DIVE into SUTD Research

Static GitHub Pages copy of the SUTD Library research knowledge map, **DIVE into SUTD Research** (Design·AI, Innovation, Venture, Exploration). The page is the same directory as the Google Apps Script web app: search SUTD researchers, subjects, research centres, collaborations and international partner institutions.

**Live site:** https://sutdlibrarybot.github.io/sutdhumanlibrary/

The original Apps Script web app stays live:

https://script.google.com/macros/s/AKfycbwBFzBOey438yJuOFKzIjIfD-BLWOp3U03HzJ11usAu7sOymPbmbltKbiUzfkRDTy7s/exec

Routes use the URL hash (`#/explore`, `#/researcher/…`, `#/subject/…`), so they work on a static host and under the `/sutdhumanlibrary/` subpath.

## Data

The records come from the SUTD Library Google Sheet. The Apps Script web app publishes that sheet as a public JSON feed, and this site loads the committed snapshot at `data.json` (a relative `./data.json` request). It does not call Apps Script from the browser.

**Refresh data** (`.github/workflows/refresh-data.yml`) downloads the feed every night at 02:00 Singapore time (`0 18 * * *` UTC). It accepts the file only when it is valid JSON, `researchers` has at least 100 entries, and `subjects` is a non-empty array. If that check passes and the file differs from the current `data.json`, the workflow commits and pushes it as `github-actions[bot]`. If validation fails, the workflow fails and `data.json` is left untouched.

Feed: https://script.google.com/macros/s/AKfycbwBFzBOey438yJuOFKzIjIfD-BLWOp3U03HzJ11usAu7sOymPbmbltKbiUzfkRDTy7s/exec?format=json

### Refresh the data by hand

1. Open the **Actions** tab of this repository.
2. Choose **Refresh data**.
3. Click **Run workflow**.

## Publishing

GitHub Pages is deployed from the repository root by **Deploy GitHub Pages** (`.github/workflows/deploy-pages.yml`). The workflow runs when `main` changes, when you run it from the Actions tab, and when **Refresh data** finishes successfully. A data commit made by the refresh workflow uses `GITHUB_TOKEN`, which does not start a push-triggered workflow, so the refresh completion starts the deploy.
