# Eriko Yamada photography

A one-page portfolio site for a freelance wedding and portrait photographer. Plain HTML and CSS, no build step.

## Files

- `index.html` holds the page content.
- `style.css` holds the styles.
- `images/` holds the six portfolio photos (`portfolio-1.jpg` to `portfolio-6.jpg`).
- `vercel.json` sets caching for the images.

## Deploy on Vercel

1. Import this repository at vercel.com/new.
2. Leave the framework preset as **Other**. Leave the build command and output directory empty.
3. Deploy. Vercel serves the repository root as a static site.

## Edit locally

Open `index.html` in a browser, or run `npx serve` in this folder.

To change a photo, replace the matching file in `images/` and update its `alt` text in `index.html`.
