# ATIH — Austine Tech Innovation Hub

Marketing website for ATIH, a software and connected-hardware studio in Kenya.
Hand-written static HTML, CSS and JavaScript. No build step, no framework, no
dependencies, no package manager.

- **Live at:** https://austinetech.dev
- **Deployed to:** a cPanel document root (static files, uploaded directly)
- **Server-side code:** none. Every page is plain HTML.

## Structure

```
index.html                 Home
about.html                 About
work.html                  Projects / case studies
gallery.html               Filterable photo gallery + lightbox
team.html                  Team
insights.html              Articles
contact.html               Contact details + mailto form
privacy.html  terms.html   Legal
services/index.html        Services overview
services/web-development.html
services/app-development.html
services/iot-solutions.html
services/saas-development.html
services/prototype-design.html

styles.css                 Every style on the site (single stylesheet)
js/main.js                 Every script on the site (single IIFE)
favicon.svg
images/                    All imagery — see images/README.txt
.well-known/               ACME challenge directory, do not delete
.htaccess  .user.ini       cPanel-generated PHP settings (see Known quirks)
```

## Editing conventions

**One stylesheet, one script.** All pages link `styles.css` and `js/main.js`
(services pages use `../`). Design tokens live in `:root` at the top of
`styles.css` — colours, spacing scale (`--space-1`…`--space-7`), easing,
hairlines. Change a token rather than hard-coding a value in a component.

**Header and footer are duplicated in every page.** There is no templating or
includes, so a nav or footer change means editing all 16 files. Keep the block
byte-identical between pages, including `../` path prefixes on services pages
and the `data-page` attribute on `<body>` (it drives the current-page nav
underline).

**JS is progressive enhancement.** Every feature is guarded: no JavaScript means
a fully readable, scrollable static page. Keep that property — check for
`IntersectionObserver`, `requestAnimationFrame` and `matchMedia` support before
using them, and honour `prefers-reduced-motion`. Scroll handlers are
throttled with `requestAnimationFrame`; new ones should be too.

**Images are responsive by variant.** Each large image ships as a base file plus
`-480`, `-960` and `-1440` (sometimes `-1920`/base) siblings, referenced with
`srcset` + `sizes`. Add a new image as the full set, and give it `loading="lazy"`
unless it is above the fold. Details in `images/README.txt`.

**Accessibility baseline to preserve:** skip link to `#main-content`, one `<h1>`
per page, `:focus-visible` outlines, `aria-expanded` on the nav toggle,
`aria-hidden` + Escape-to-close on the gallery lightbox.

## Deployment

Upload changed files over FTP/SFTP into the document root. There is no build or
compile step, so what is in this folder is exactly what ships.

Note that `styles.css` and `js/main.js` are linked **without a cache-busting
query string**. After uploading a change to either, hard-refresh to confirm it
applies, and expect returning visitors to see the old file until their cache
expires.

## Known quirks

- `.htaccess` and `.user.ini` are cPanel-generated and should be edited only via
  cPanel's MultiPHP INI Editor. They register a PHP 8.2 handler and an error log
  path, although this site has no PHP files. Harmless; leave alone.
- `contact.html` has no backend. `js/main.js` builds a `mailto:` URL from the
  form fields and hands it to the visitor's mail app. There is no server-side
  validation and no spam protection.
- `gallery.html` opens the lightbox from a click handler on each `<article>`.
  Cards are not focusable, so the lightbox is currently mouse/touch only.
- Some images under `images/` are not referenced by any page; `images/README.txt`
  lists them so they can be used or deleted.
