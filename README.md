# hassan.dev

Personal portfolio of Muhammad Hassan, software engineer. Live site: https://hassan-dev-sage.vercel.app

![Screenshot of the hassan.dev hero section](.github/screenshot.png)

## About

A single-page portfolio with sections for About, Experience, Projects, Skills, Education and Contact. It is for recruiters, hiring managers and collaborators who want to see my work; the site itself has the full background.

## Tech

- Plain HTML, CSS and JavaScript in one `index.html`. No framework and no build step.
- Hosted on Vercel. `vercel.json` serves the files as a static site, routes the favicons and `resume.pdf` to their files, and sends every other path to `index.html`.

## Project structure

```
.
├── index.html              # the site
├── resume/
│   └── resume.html         # résumé source
├── resume.pdf              # generated from resume/resume.html
├── scripts/
│   └── build-resume.sh     # regenerates resume.pdf
├── favicon.svg
├── favicon-32x32.png
├── apple-touch-icon.png
└── vercel.json             # static build and routing
```

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```sh
npx serve .
```

## Résumé

Edit `resume/resume.html`, then regenerate the PDF:

```sh
scripts/build-resume.sh
```

This writes `resume.pdf` at the repo root. The script prints the page with headless Google Chrome, so it needs macOS with Chrome installed at the default path (`/Applications/Google Chrome.app`).

## Deployment

The site is deployed on Vercel, and changes pushed to `main` are deployed there.

## License

MIT, see [LICENSE](LICENSE).
