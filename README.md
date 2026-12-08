# Md. Ariful Islam — Portfolio Website

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript. It has no build step or package dependencies and is ready for GitHub Pages.

## Files

- `index.html` — page content and metadata
- `styles.css` — responsive styling and visual system
- `script.js` — mobile navigation, reveal-on-scroll effects, and current year
- `assets/favicon.svg` — site favicon

## Preview locally

Open `index.html` in a browser. For a local server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a repository on GitHub, for example `ariful-portfolio`.
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root (not inside another nested folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/(root)` folder, then save.
6. GitHub will publish the site at a URL similar to `https://YOUR-USERNAME.github.io/ariful-portfolio/`.

For a personal user site at `https://YOUR-USERNAME.github.io/`, name the repository exactly `YOUR-USERNAME.github.io`.

## Personalize before publishing

Search in `index.html` and replace or confirm these items:

- `Md. Ariful Islam` and the professional summary
- LinkedIn URL (currently set to the URL supplied in the request)
- Experience descriptions, role titles, and dates
- Skills and focus areas
- Open Graph URL (`https://your-username.github.io/`)

The supplied LinkedIn page could not be retrieved by the public browser. The professional role and experience summary here were drafted from the publicly accessible Ostad instructor profile. Please confirm every role, date, and technical skill before publishing.

### Add your own photo

Put your chosen image in `assets/` (for example `assets/profile.jpg`), then replace the `.hero-visual` markup in `index.html` with an `<img>` element and add appropriate CSS. No unverified personal image is bundled with this project.

## Notes

- This is a static site. It does not need Node.js, npm, a database, or a server.
- The contact button opens LinkedIn because no public email address was supplied.
- The focus-area cards describe areas of experience rather than inventing named client projects.
