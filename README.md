# Mission Veterans Expo 2027 — Public QR Web Pages

Ready-to-host static website for the 2027 Mission Veterans Expo public flyer QR codes.

## Permanent Public URLs (No Login Required)
Once published to GitHub Pages, Cloudflare Pages, or Netlify at `https://<your-site>/`:

- **QR 2 (Expo Timeline):** `https://<your-site>/`
- **QR 3 (Interior Map):** `https://<your-site>/interior/`
- **QR 4 (Parking Map):** `https://<your-site>/parking/`

## How to Publish Free on GitHub Pages (2 Minutes)
1. Create a new **public** GitHub repository (for example, `mission-veterans-expo-2027`).
2. Upload the contents of this folder (`index.html`, `logo.png`, `interior/`, `parking/`) to the root of the `main` branch.
3. In the repository, go to **Settings > Pages**, set Source to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Your live URLs will be active within 1–2 minutes.

## How to Update Documents Without Replacing QR Codes
- **Update the schedule:** Edit `index.html` and commit/upload.
- **Swap in the final PowerPoint Interior Map:** Export Slide 6 as `floor-plan.png`, upload it to `interior/floor-plan.png`, and uncomment the `<img>` tag in `interior/index.html`.
- **Update the Parking Map:** Replace `parking/fairgrounds-aerial.png` or edit `parking/index.html`.

Because the URLs stay fixed, the printed QR codes never need to be replaced.
