# Upload & Setup Guide

## Files in this package

- `README.md` — replace the current profile README.
- `assets/profile-banner.jpg` — locally hosted profile banner.
- `assets/gagan-engineering-workspace.jpg` — latest generated engineering-studio portrait.
- `metrics.svg` — a valid local placeholder so the metrics panel never appears as a broken image.
- `.github/workflows/profile-metrics.yml` — refreshes the metrics dashboard daily.
- `COPYRIGHT.md` and `LICENSE` — repository ownership notice.

## Upload to GitHub

1. Open `https://github.com/GaganKirthiPN/GaganKirthiPN`.
2. Upload the contents of this package to the repository root (not the outer ZIP folder).
3. Keep the folder paths exactly as shown, especially `assets/` and `.github/workflows/`.
4. Commit the changes to the `main` branch.
5. Open the repository's **Actions** tab, select **Profile Metrics**, and choose **Run workflow**.
6. After the workflow completes, refresh the profile README.

## Metrics token

The workflow can start with GitHub's built-in token. For more complete account-level metrics, create a personal access token with the scopes required by the Metrics project, add it under:

`Repository → Settings → Secrets and variables → Actions → New repository secret`

Use the secret name `METRICS_TOKEN`. Never place a personal access token in `README.md` or commit it to the repository.

## Important

- The README uses local images for the banner and portrait; they do not depend on third-party image-hosting services.
- The metrics panel starts with a local placeholder and is replaced by the workflow output.
- If the workflow is not enabled or fails, the placeholder remains visible instead of a broken image.
- This package updates the profile repository only. It does not automatically modify copyright notices in your other repositories; those need separate updates.
