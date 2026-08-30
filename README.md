# Komoreli — Pi landing-page demo

A static landing-page experiment for the Pi article series, built and refined through conversations with Pi. It uses plain HTML, CSS, JavaScript, and local image files.

This is a fictional project demonstration, not a live subscription business. Prices are sample content, and the signup form does not store email addresses or create subscriptions.

## Website files

- `index.html` — page content and interactions
- `style.css` — page styles
- `hero.jpg`, `atmosphere.jpg`, `texture-stone.jpg` — local image assets

Keep images beside the page unless you also update their relative paths in the HTML or CSS. To preview locally, open `index.html` in a browser.

## Publishing

GitHub Pages publishes the `main` branch from the repository root. The `.nojekyll` file keeps this a plain static-file deployment.

Live site: https://isaaacme.github.io/pi-komoreli-demo/

After making changes, review and publish only the intended website files:

```bash
git status --short
git add index.html style.css hero.jpg atmosphere.jpg texture-stone.jpg
git diff --cached --stat
git commit -m "Update landing page"
git push origin main
```

Add any new website image files explicitly as well. GitHub Pages redeploys after a push to `main`.

## Files kept local

`.gitignore` excludes `index.json`, the model summary (`pi_free_models_summary.md`), `py3models.md`, reference screenshots, local Pi state, environment files, logs, and macOS metadata. Those files remain on the computer and are not part of the public repository.
