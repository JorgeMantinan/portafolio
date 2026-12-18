# Portfolio

> 🇬🇧 English · 🇪🇸 [Español](README.md)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f)](https://jorgemantinan.github.io/portafolio/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS GRID](https://img.shields.io/badge/CSS-GRID-264DE4)](https://css-tricks.com/snippets/css/complete-guide-grid/)
[![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)](https://sass-lang.com/)
[![Bootstrap 5.0.2](https://img.shields.io/badge/Bootstrap-5.0.2-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

Personal portfolio site of **Jorge Mantiñán**, published on GitHub Pages at
<https://jorgemantinan.github.io/portafolio/>. A single static page
(HTML + CSS GRID + Sass + jQuery) that works as my personal site —
who I am, projects, courses and contact.

> The project started in 2021 as an exercise to learn CSS GRID (that's why the
> local folder and the git history keep the name `css-grid`) and over time it
> became my portfolio. The repository is now called `portafolio` (formerly
> `css-grid`).

## Sections

- **Header** with responsive menu (hamburger on mobile), social links and a
  back-to-top button.
- **About me**: popup with a short personal introduction.
- **Projects**: cards with technologies and their own background; clicking one
  opens a slider with the project's views (images, arrows, "Visit site" link and
  an expandable description). Clicking outside the popup also closes it.
  Linked projects: personal site, projects for companies, MantiRenfe,
  MantiGestor, MantiTwitch and a public-tender bot.
- **Courses**: thematic blocks; each pill opens a popup with its details
  (including training, languages and extra experience).
- **Contact** and **cookie notice** (`cookies.html`).

## Stack

- HTML5 + CSS GRID (main layout, no grid frameworks).
- Sass (sources in `sass/`, compiled to `css/`).
- Bootstrap 5.0.2 (utilities only, downloaded into `libs/`).
- JavaScript + jQuery (menu, popups, slider).
- Google Fonts (Montserrat) and FontAwesome (CDN).

## Structure

```
index.html              Single page
cookies.html            Cookie notice
css/                    Compiled CSS (styles.css = Bootstrap, global.css = own styles)
sass/                   Sass sources (global.scss imports header, main-content, footer,
                        aboutme, slider-project, cookies and popup-courses)
js/                     navbar.js, aboutme.js, slider-project.js, courses.js, go-top.js
img/                    Images and project screenshots
libs/bootstrap-5.0.2/   Bootstrap downloaded locally
```

`index.html` only loads `css/styles.css` and `css/global.css`; everything of
ours lives in `global.css` (never edit it by hand: recompile it from Sass).

## Local development

Static site: open `index.html` in the browser (or serve the folder with
`npx serve .`).

After modifying any `.scss`:

```bash
npx sass sass/global.scss css/global.css
npx sass sass/styles.scss css/styles.css
```

## Publishing

- `master` = production (what's published). `develop` = workbench.
- GitHub Pages deploys `master` → <https://jorgemantinan.github.io/portafolio/>.
- The mirror repository `jorgemantinan.github.io` publishes the site at the
  **root** → <https://jorgemantinan.github.io/> and syncs itself every 30 minutes
  from `master` (`sync.yml` workflow).

## Maintenance

Commits up to `f359da7` (August 2021) were made by hand; since then the project
is fixed and improved with AI assistance, and every change is documented in its
commit. The project memory for agents lives in `AGENTS.md`.

## Original sources

- Youtube Channel - FalconMasters => https://www.youtube.com/playlist?list=PLhSj3UTs2_yWsFd43wpLog5HUFzDgIbWj
- Mozilla Developer => https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
- CSS Tricks => https://css-tricks.com/snippets/css/complete-guide-grid/
- Download Bootstrap 5.0 => https://www.youtube.com/watch?v=rIEoF6B_GNY (part 3 for modify boostrap variables
- Responsive Menu => https://www.youtube.com/watch?v=vFgtwsZVybY&t=1627s
