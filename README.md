# PG Receptionist — Vercel wrapper

This lightweight Vercel site provides a corporate green branded shell around the currently working Google Apps Script web app. It does **not** replace the backend or database:
- Google Apps Script continues to handle registration, checkout, monitoring, history and dashboard.
- Google Sheet remains the existing database.
- This wrapper simply hosts the app under a Vercel URL and preserves the existing behavior.

## Deploy
1. Put `index.html` and `pg-logo.png` in a GitHub repository root.
2. In Vercel, import that repository.
3. Framework preset: **Other**; build command and output directory can be left blank/default (static HTML).
4. Deploy.
5. Open the Vercel URL and test all menu pages and registration/checkout.

## Important
The current Apps Script URL is embedded in `index.html`. If you redeploy the Apps Script and its URL changes, replace the iframe `src` with the new deployment URL.

This is a safe first migration / hosting bridge. It keeps the existing Apps Script application intact. A future fully separated frontend would require an API layer and CORS/authentication design; do not remove the existing deployment until that is tested.
