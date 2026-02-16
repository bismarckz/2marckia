# CLAUDE.md - AI Assistant Guide for 2marckia

## Project Overview

**2marckia** is a static marketing website for a web design and development agency. The site is written in Spanish and showcases service packages for building "intelligent" web pages with AI/ML integration. The tagline is *"Construcción y Diseño de Páginas web inteligentes"* (Construction and Design of Intelligent Web Pages).

**Author:** bismarckz

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (jQuery-based)
- **Backend:** PHP (contact form only)
- **CSS Framework:** Bootstrap 4
- **JS Library:** jQuery 3.5.1
- **No build system, no package manager, no bundler** — all assets are served directly as static files

## Directory Structure

```
/
├── index.html                  # Homepage (main entry point)
├── autoAdmin.html              # Product page: Auto-Admin package
├── contact.html                # Contact page
├── empresario.html             # Product page: Empresario package
├── microEmpresario.html        # Product page: Micro-Empresario package
├── negocioInteligente.html     # Product page: Negocio Inteligente package
├── webCoorporativo.html        # Product page: Web Corporativo package
├── webEmprendedor.html         # Product page: Web Emprendedor package
├── css/                        # Stylesheets
│   ├── bootstrap.min.css       #   Bootstrap 4 framework
│   ├── style.css               #   Main site styles (primary custom CSS)
│   ├── responsive.css          #   Media queries for responsive layout
│   ├── custom.css              #   Override/extension styles (minimal)
│   ├── animate.css             #   CSS animations library
│   ├── pogo-slider.min.css     #   Slider component styles
│   ├── magnific-popup.css      #   Lightbox/popup styles
│   ├── font-awesome.min.css    #   Font Awesome icon library
│   ├── flaticon.css            #   Custom icon font
│   ├── flashy.min.css          #   Flash effect styles
│   └── timeline.css            #   Timeline component styles
├── js/                         # JavaScript files
│   ├── jquery.min.js           #   jQuery 3.x
│   ├── bootstrap.min.js        #   Bootstrap JS
│   ├── popper.min.js           #   Popper.js (Bootstrap dependency)
│   ├── custom.js               #   Main site behavior (scroll, nav, gallery, isotope)
│   ├── contact-form-script.js  #   AJAX contact form submission
│   ├── slider-index.js         #   Pogo Slider initialization
│   ├── isotope.min.js          #   Filtering/masonry layout
│   ├── jquery.magnific-popup.min.js  # Lightbox gallery
│   ├── jquery.pogo-slider.min.js     # Image carousel
│   ├── form-validator.min.js   #   Client-side form validation
│   ├── images-loded.min.js     #   Image preloading (note: filename typo is intentional)
│   └── smoothscroll.js         #   Smooth scroll behavior
├── php/                        # Server-side scripts
│   └── form-process.php        #   Contact form handler (email via PHP mail())
├── fonts/                      # Web font files
│   ├── Flaticon.*              #   Custom icon font (eot, svg, ttf, woff)
│   └── fontawesome-webfont.*   #   Font Awesome (otf, eot, svg, ttf, woff, woff2)
├── images/                     # Image assets (logos, banners, architecture diagrams, product images)
└── paquetes/                   # Alternate/minified versions of product pages
    ├── autoAdmin.html
    ├── empresario.html
    ├── microEmpresario.html
    ├── negocioInteligente.html
    ├── webCoorporativo.html
    └── webEmprendedor.html
```

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | Main homepage — hero slider, services, gallery, contact form, footer |
| `css/style.css` | Primary custom stylesheet (~40 KB); edit this for site-wide style changes |
| `css/responsive.css` | Responsive breakpoints and mobile layout adjustments |
| `css/custom.css` | Small override file for quick custom tweaks |
| `js/custom.js` | Core site behavior: preloader, fixed navbar, isotope filtering, gallery popup, scroll-to-top |
| `js/contact-form-script.js` | AJAX form submission to `php/form-process.php` |
| `php/form-process.php` | Server-side form processing; validates fields and sends email |

## External Dependencies (CDN)

These are loaded from CDNs in the HTML `<head>`:

- **jQuery 3.5.1** — `cdn.jsdelivr.net/npm/jquery@3.5.1`
- **FancyBox 3.5.7** — `cdn.jsdelivr.net/gh/fancyapps/fancybox@3.5.7`
- **Google Fonts** — Lato, Poppins, Montserrat, Great Vibes, Raleway

## Development Workflow

### No Build Step

This is a plain static site. There is no compilation, transpilation, or bundling step. Edit HTML/CSS/JS files directly and serve them.

### Local Development

To preview the site locally, use any static file server. PHP's built-in server is needed if you want the contact form to work:

```bash
php -S localhost:8000
```

Or for static-only preview (no PHP form processing):

```bash
python3 -m http.server 8000
```

### No Tests, No Linting, No CI/CD

There are no automated tests, linting configurations, CI/CD pipelines, or code quality tooling configured for this project.

## Coding Conventions

### HTML

- Pages use Bootstrap 4 grid system (`container`, `row`, `col-*` classes)
- Navigation uses Bootstrap's scrollspy (`data-spy="scroll"` on `<body>`)
- Section-based layout with semantic IDs for anchor navigation (e.g., `#home`, `#service`, `#contact`)
- Language: Spanish content throughout; HTML `lang` attribute is empty

### CSS

- `style.css` is the main stylesheet — most custom styles live here
- `responsive.css` handles media queries separately
- `custom.css` is for small overrides (currently near-empty)
- Class naming follows Bootstrap conventions, with custom classes like `.top-header`, `.properties-menu`, `.properties-list`

### JavaScript

- jQuery-based, using IIFE pattern: `(function($) { "use strict"; ... }(jQuery));`
- Event binding via `$(window).on(...)` and `$(document).ready(...)`
- Isotope library used for portfolio/property filtering
- Magnific Popup for image gallery lightboxes

### PHP

- Single file (`form-process.php`) handles contact form
- Uses PHP `mail()` function directly
- Fields: `name`, `email`, `guest` (subject/type), `event`, `message`

## Known Issues

1. **Malformed email address** in `php/form-process.php:43`: The recipient is set to `2marckia@gmail.com@gmail.com` (double `@gmail.com`). This should likely be `2marckia@gmail.com`.
2. **Missing favicon**: The favicon `href` is set to `#` placeholder.
3. **Missing apple-touch-icon**: Also set to `#` placeholder.
4. **Typo in filename**: `js/images-loded.min.js` (should be "loaded") — do not rename without updating all HTML references.
5. **Typo in page name**: `webCoorporativo.html` has double "o" — do not rename without updating all internal links.

## Architecture Notes

- The site has two sets of product pages: root-level HTML files and minified copies in `/paquetes/`. When editing product pages, check if both copies need updating.
- Navigation links in `index.html` point to root-level product pages (e.g., `empresario.html`), not the `/paquetes/` versions.
- All JS libraries are vendored locally in `/js/` except jQuery and FancyBox which are loaded from CDN.

## Important Cautions

- **No sanitization on PHP form input** — the contact form passes user input directly to `mail()`. This is a security concern (header injection) if the site is deployed publicly.
- **No CSRF protection** on the contact form.
- **viewport meta disables user scaling** (`user-scalable=no`) — this is an accessibility concern.
