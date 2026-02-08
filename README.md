# PhD Presentation — Sleep × Mattress Dashboard

Landing page and interactive dashboard for sleep tracking technologies, mattress technologies, and research limitations (PhD project, Nottingham Trent University).

## One-link GitHub Pages

Everything is set up so you can host this on **one URL**:

- **Landing page** (with `bg.png` background) = your site root
- **Sleep × Mattress dashboard** = linked from the landing (“Open Dashboard”)

### Deploy to GitHub Pages

1. **Push this folder as a GitHub repo**
   - Create a new repository on GitHub (e.g. `phd-dashboard` or `PHD-Presentation`).
   - From this folder:
     ```bash
     git init
     git add index.html dashboard.html sleep_mattress_dashboard_theme_landscape.html bg.png .nojekyll README.md
     git commit -m "Add dashboard and GitHub Pages setup"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
     git push -u origin main
     ```

2. **Turn on GitHub Pages**
   - Repo → **Settings** → **Pages**.
   - Under **Build and deployment**:
     - **Source**: Deploy from a branch
     - **Branch**: `main` (or `master`) → **/ (root)** → Save

3. **Your single link**
   - After a minute or two, the site will be at:
     - **https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/**
   - That URL shows the landing page (with `bg.png`). Click **Open Dashboard** to open the full Sleep × Mattress dashboard.

### Files included

| File | Purpose |
|------|--------|
| `index.html` | Landing page (same as dashboard landing) — **this is what loads at your single link** |
| `dashboard.html` | Same landing; optional duplicate entry |
| `sleep_mattress_dashboard_theme_landscape.html` | Full interactive dashboard (tabs, cards, details, references) |
| `bg.png` | Background image for the landing page |
| `.nojekyll` | Tells GitHub Pages not to use Jekyll (keeps all files served as-is) |

If you use a **custom domain**, set it under **Settings → Pages → Custom domain**; the same single link will then use your domain.
