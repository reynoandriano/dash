# QTRUST × AHM — SeQure Dashboard Suite

Static BI dashboard prototypes for QR-based product authentication (SeQure). Pure HTML — no build step, no server, no external dependencies (Chart.js is bundled inline).

## Contents

| File | Description |
|------|-------------|
| `index.html` | Landing page linking all dashboards |
| `Dashboard_Executive_QTrust_AHM.html` | Level 1 — Executive (Top Management) |
| `Dashboard_Executive_Detail_QTrust_AHM.html` | Per-metric detail pages for Level 1 |
| `Dashboard_Manager_QTrust_AHM.html` | Level 2 — Manager (Tactical) |
| `Dashboard_Manager_Detail_QTrust_AHM.html` | Per-metric detail pages for Level 2 |
| `Dashboard_Operations_QTrust_AHM.html` | Level 3 — Operations (incl. QR Journey Tracker) |
| `Dashboard_Operations_Detail_QTrust_AHM.html` | Per-metric detail pages for Level 3 |
| `Dashboard_Client_Operations_QTrust_Internal.html` | Internal — QTRUST client-operations console |

Dashboards link to each other and to detail pages by relative filename, so **keep all files in the same folder**.

## Publish with GitHub Pages

1. Create a repository and push these files to the **root** of the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "QTRUST SeQure dashboard suite"
   git branch -M main
   git remote add origin git@github.com:qtrust-id/<repo-name>.git
   git push -u origin main
   ```
2. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then select **Branch: `main` / root** and save.
3. The site goes live at `https://qtrust-id.github.io/<repo-name>/` within a minute or two. `index.html` is the entry point.

The included `.nojekyll` file disables Jekyll processing so all files are served as-is.

## Notes

- **Prototype with illustrative data.** All figures are sample data. Client names other than AHM, and oil-maker vendor names, are placeholders.
- **Visibility.** A public GitHub Pages site is reachable by anyone with the URL. Several views are labelled “Confidential — internal”; review before publishing publicly, or use a private repository / restricted hosting if real data is added later.
- **Distribution stage** is intentionally shown as “not measured” — that data lives in AHM’s internal system and is not yet available to QTRUST.
