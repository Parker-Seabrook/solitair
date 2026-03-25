# Solitair

Single-file Klondike Solitaire built to run directly from `file://` and to publish cleanly on GitHub Pages.

## Main file

The shareable app is:

`solitair-standalone.html`

The root `index.html` redirects to that standalone file so the repo can publish from GitHub Pages without any build step.

## Publish on GitHub Pages

1. Push this folder to your GitHub repo.
2. In GitHub, open `Settings` -> `Pages`.
3. Under `Build and deployment`, set:
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
4. Save.

Your site will then publish at:

`https://parker-seabrook.github.io/solitair/`

## Local use

You can also open `solitair-standalone.html` directly from your computer with no localhost server, no Node install, and no build step.
