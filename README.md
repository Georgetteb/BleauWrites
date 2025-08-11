# BleauWrites — Georgette Bleau

A simple, static author site you can deploy to **GitHub Pages**.

## Pages
- `/index.html` — Home
- `/about.html` — About
- `/works.html` — Works in Progress (*Mercy*, *On the Hill*, *The Therapist*)
- `/blog.html` — Blog
- `/contact.html` — Contact

## Quick Start (local preview)
Open `index.html` in your browser.

## Deploy to GitHub Pages
1. Create a new repo on GitHub (e.g., `bleauwrites`).
2. Push these files to the repo root on the `main` branch.
3. In GitHub: **Settings → Pages**. Set **Source** to “GitHub Actions” (no branch selection needed).
4. Commit the workflow below (already included in `.github/workflows/deploy.yml`). On push to `main`, it deploys automatically.
5. Your site will be live at: `https://<your-username>.github.io/<repo-name>/`

## Customize
- Replace `assets/profile.jpg` with your headshot (same filename to keep links intact).
- Edit copy in the HTML files.
- Colors & typography live in `css/style.css`.

## Bubble.io (optional)
If you’re using Bubble, import your content via the provided CSVs from earlier and upload the PNG covers in `assets/`.

---

© 2025 Georgette Bleau. All rights reserved.
