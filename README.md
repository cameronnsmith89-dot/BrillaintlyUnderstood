# Bro — Project Documentation (GitHub Pages bundle)

Self-contained static site. `index.html` has all CSS, JS, and graphics inline —
no external dependencies, no build step, no network calls.

## Contents
- `index.html` — the documentation (renamed from `PROJECT_DOCUMENTATION.html`).
- `.nojekyll` — tells GitHub Pages to skip Jekyll and serve files as-is.

## Deploy to GitHub Pages

### Option A — `/docs` folder on `main` (simplest)
1. Move/copy these files into a `docs/` folder at the repo root, then push.
2. Repo → **Settings** → **Pages**.
3. **Source:** Deploy from a branch → **Branch:** `main` → **Folder:** `/docs` → **Save**.
4. Wait ~1 min → site is live at `https://<user>.github.io/<repo>/`.

### Option B — dedicated `gh-pages` branch
```powershell
git checkout --orphan gh-pages
git rm -rf .
Copy-Item .\deploy\* . -Recurse -Force   # bring in index.html + .nojekyll
git add -A
git commit -m "Publish docs"
git push origin gh-pages
```
Then Settings → Pages → Source: `gh-pages` / root.

### Option C — GitHub Actions (auto-deploy)
Settings → Pages → **Source: GitHub Actions**, then add a workflow that uploads this
folder as the Pages artifact (`actions/upload-pages-artifact` with `path: deploy`).

## Notes
- `.nojekyll` is important: without it, GitHub's Jekyll build ignores files/folders that
  start with `_`. Keep it in the published folder.
- GitHub Pages **cannot set custom HTTP headers** — there's no `_headers`/`web.config`
  equivalent. The page works fine without them.
- The site is served under a subpath (`/<repo>/`). All links here are relative/internal
  anchors, so that's fine.

## Updating
Source of truth is `../PROJECT_DOCUMENTATION.html`. After editing it:
```powershell
Copy-Item ..\PROJECT_DOCUMENTATION.html .\index.html -Force
```
Then commit and push.
