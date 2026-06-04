# Warehouse PLC Automation Dashboard

This is a GitHub Pages ready React/Vite project for the interactive Warehouse PLC Automation Dashboard.

## Important

Do **not** upload the ZIP file itself to GitHub.

Extract the ZIP first, then upload the files inside it so that these files are at the repository root:

- `package.json`
- `index.html`
- `vite.config.ts`
- `src/App.tsx`
- `.github/workflows/deploy.yml`

If `package.json` is inside another folder in your repository, GitHub Actions will not find it.

## Run locally

```bash
npm install
npm run dev
```

## Deploy to GitHub Pages

1. Create a new GitHub repository.
2. Extract this ZIP.
3. Upload **all extracted files and folders** to the root of the repository.
4. Commit to the `main` branch.
5. Go to **Settings → Pages**.
6. Under **Build and deployment**, select **GitHub Actions**.
7. Go to the **Actions** tab and wait for `Deploy to GitHub Pages` to finish.
8. Open **Settings → Pages** to copy the shareable link.

## Included logic

- Interactive physical PLC panel
- Lighting and roof control
- HVAC and temperature control
- Fire emergency system
- Rack storage
- Tank and drain control
- Leak sensor: alarm + emergency lights ON, primary and backup pumps OFF, immediate reset with no timer
