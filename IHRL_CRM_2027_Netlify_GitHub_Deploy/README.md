# IHRL CRM & Stamp Inventory 2027 — Netlify & GitHub Pages Package

## Option 1: Netlify (Fastest)
1. Extract this ZIP so `index.html` and `netlify.toml` are at the root of the folder.
2. Go to https://app.netlify.com/ -> **Sites** -> **Add new site** -> **Deploy manually** (or drag-and-drop the extracted folder).
3. Open your live `*.netlify.app` URL.

## Option 2: GitHub Pages (Free & Reliable for Teams)
1. Create a new GitHub repository and upload all files from this folder (including `.github/workflows/deploy.yml`).
2. In GitHub **Settings -> Pages**, set **Source** to **GitHub Actions**.
3. Wait for the workflow to finish and open your `*.github.io` URL.

## Option 3: Vercel
- `vercel.json` is also included if you deploy via Vercel CLI (`vercel --prod`).

## Google Sheets Sync
Open the live URL, paste your Google Apps Script `/exec` URL in the top strip, click **Save URL**, then **1-Click Push to GS**.
