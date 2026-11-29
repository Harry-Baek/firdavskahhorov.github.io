# Firdavs Kahhorov: personal homepage

Personal homepage for the SWE2021 assignment, hosted with GitHub Pages at
`https://firdavskahhorov.github.io`.

The site is written from scratch in plain HTML and CSS. It uses no template, no build step and no JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | All page content: About, Education, Projects, Interests, Experience, Contact |
| `style.css` | Layout, colors and fonts (colors and fonts are variables at the top of the file) |
| `favicon.ico` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run it locally

```bash
git clone https://github.com/firdavskahhorov/firdavskahhorov.github.io.git
cd firdavskahhorov.github.io
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly in a browser also works.

## Edit the site

- **Text:** edit the matching `<section>` in `index.html`.
- **Colors and fonts:** change the variables in the `:root` block at the top of `style.css`.
- **A new project or interest:** copy one `<article class="entry">` block inside its section.
- **A photo:** put it in the repository, add `<img src="photo.jpg" alt="Describe the photo">` to the hero, and keep the alt text meaningful.

## Deploy

1. Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Push to `main`. The latest run in the Actions tab should show a green check.
3. Settings → General → Features: keep **Issues** enabled.

## Credits

- Fonts: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) and [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) from Google Fonts (SIL Open Font License).
