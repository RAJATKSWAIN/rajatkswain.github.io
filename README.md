# Rajat Kumar Swain — Portfolio

A single-page portfolio for Rajat Kumar Swain, Oracle Database Engineer and PL/SQL Specialist.

## Files

- `index.html` — the complete site. All custom CSS and JavaScript are embedded in this file.
- `.github/workflows/pages.yml` — GitHub Actions workflow that publishes the site to GitHub Pages.
- `README.md` — this guide.

## Preview locally

Open `index.html` directly in a browser, or serve the folder with:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on GitHub Pages

The site is deployed by GitHub Actions to `https://rajatkswain.github.io/` on every push to `master`.

One-time repository setup:

1. In GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `master` — or run the **Deploy portfolio to GitHub Pages** workflow manually from the **Actions** tab.

The workflow uploads the repository root as the Pages artifact and deploys it with the official
`actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages` actions.
No build step is required.

If a deployment appears stuck, open the **Actions** tab and re-run the failed job; the legacy
Jekyll builder is not used.

## Content sources

Profile, stack, project and experience data mirror the GitHub profile at
[github.com/RAJATKSWAIN](https://github.com/RAJATKSWAIN) (profile README, pinned repositories,
public repo languages) as of December 2026. When the GitHub profile changes, update the
corresponding blocks in `index.html`:

- Hero, About and profile card — role, company, location, focus.
- Stack section — databases, languages, tools, ETL/BI tooling, AI-assisted workflow.
- Selected work — five flagship enterprise platforms, then the open-source cards
  (LMS_REV_1.0, RMIT Group, Geek Infotech, this portfolio, GitHub profile README).
- Experience — one timeline entry per role, with its project and delivery highlights.

## Notes

- Fonts, icons, and Tailwind are loaded from CDNs, so the page needs an internet connection.
- Brand icons use Font Awesome and Devicon; social links carry brand-colour hover states.
- The contact form validates in the browser, then opens the visitor's email app with a prefilled message. Nothing is stored or sent by the site itself.
- All content lives in the single HTML file. Styles are in the `<style>` block in `<head>`; interactions are in the `<script>` block before `</body>`.
- Add `?v=2`-style cache-busting only if a CDN change needs to be forced; GitHub Pages serves the latest commit within a minute of a successful deployment.
