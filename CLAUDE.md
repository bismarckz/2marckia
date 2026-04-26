# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**2marckia** is a static marketing website for a web design agency. It showcases service packages and includes a contact form with PHP backend processing.

## Development

No build system or package manager. Serve directly with any web server:

```bash
# Python (quick local server)
python3 -m http.server 8000

# PHP built-in server (required for contact form)
php -S localhost:8000
```

The contact form (`php/form-process.php`) requires PHP 5.4+ to function; all other features work with static file serving.

## Architecture

**Static HTML site** with no JavaScript bundling or CSS preprocessing.

- **`index.html`** — Main landing page (hero slider, services, portfolio, testimonials)
- **`contact.html`** — Contact page with AJAX form submission
- **`autoAdmin.html`, `empresario.html`, `negocioInteligente.html`, `microEmpresario.html`, `webEmprendedor.html`, `webCoorporativo.html`** — Individual service package detail pages
- **`paquetes/`** — Duplicate of the package pages served under a subdirectory path

### Frontend Libraries (all vendored under `css/` and `js/`)

| Library | Purpose |
|---|---|
| Bootstrap 4 | Layout and responsive grid |
| jQuery | DOM manipulation and AJAX |
| Pogo Slider | Hero image carousel |
| Magnific Popup | Portfolio lightbox gallery |
| Isotope | Portfolio filtering/sorting |
| FancyBox | Advanced lightbox |
| Animate.css | Entry and hover animations |

### Contact Form Flow

1. User submits `contact.html` form
2. `js/contact-form-script.js` validates fields and sends AJAX POST to `php/form-process.php`
3. `php/form-process.php` emails submission to `2marckia@gmail.com`

### Known Issues

- `php/form-process.php` has no CSRF protection, input sanitization, or email header injection prevention
- The hardcoded recipient email in `form-process.php` contains a typo (`@gmail.com@gmail.com`)
