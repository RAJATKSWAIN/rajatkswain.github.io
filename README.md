# Rajat Kumar Swain — Portfolio

A single-page portfolio for Rajat Kumar Swain, Oracle Database Engineer and PL/SQL Specialist.

## Files

- `index.html` — the complete site. All custom CSS and JavaScript are embedded in this file.
- `README.md` — this guide.

## Preview locally

Open `index.html` directly in a browser, or serve the folder with:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on GitHub Pages

This repository is configured for `https://rajatkswain.github.io/`.

1. Commit and push `index.html` to the root of the `master` (or `main`) branch.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select the branch, and set the folder to **/ (root)**.

No build step is required.

## Notes

- Fonts, icons, and Tailwind are loaded from CDNs, so the page needs an internet connection.
- The contact form validates in the browser, then opens the visitor's email app with a prefilled message. Nothing is stored or sent by the site itself.
- All content lives in the single HTML file. Styles are in the `<style>` block in `<head>`; interactions are in the `<script>` block before `</body>`.
