# Premium Physiotherapy Clinic Template

A premium, fully responsive physiotherapy & rehabilitation clinic website template built with plain HTML5, CSS3 and vanilla JavaScript — no frameworks required.

## What's Included

```
premium-physiotherapy-clinic-template/
├── index.html            Homepage
├── about.html             About the clinic + team
├── services.html          Services overview
├── treatments.html        Full list of conditions treated
├── gallery.html            Filterable image gallery + lightbox
├── faq.html                 FAQ accordion
├── contact.html            Contact form + map + clinic hours
├── appointment.html      Appointment booking form
├── 404.html                  Custom error page
├── README.md
└── assets/
    ├── css/
    │   ├── style.css         Core design system & components
    │   ├── responsive.css    Breakpoints (desktop → mobile)
    │   └── animations.css    Keyframes & motion
    ├── js/
    │   └── script.js         All interactivity (vanilla JS)
    └── images/                Placeholder images (replace these)
```

## Quick Customization Checklist

1. **Clinic name** — Find & replace `[Clinic Name]` across all HTML files.
2. **Phone number** — Replace `[Phone Number]`, `[PhoneNumber]` (used in `tel:` links).
3. **Emergency number** — Replace `[Emergency Number]` / `[EmergencyNumber]`.
4. **Email** — Replace `[Email]`.
5. **Address** — Replace `[Clinic Address, City, State, ZIP]` and `[Clinic+Address]` in the Google Maps embed on `contact.html`.
6. **WhatsApp** — Replace `[WhatsAppNumber]` in the floating WhatsApp button (international format, no `+` or spaces, e.g. `919876543210`).
7. **Logo** — The logo is currently an inline SVG mark inside `.brand-logo`. Replace it with an `<img>` tag pointing to your logo file, or update the SVG path/colors.
8. **Doctor names & bios** — Replace `[Doctor Name]` placeholders in `index.html` and `about.html`.
9. **Images** — Every image in `assets/images/` is a placeholder generated for this template. Replace with real photography (same filenames, or update the `src` paths).
10. **Google Maps** — In `contact.html`, replace the iframe `src` with your clinic's real embed link from Google Maps ("Share" → "Embed a map").

## Color Palette (CSS Variables)

Defined in `assets/css/style.css` under `:root`:

| Token | Hex |
|---|---|
| `--color-primary` | `#0F766E` |
| `--color-secondary` | `#14B8A6` |
| `--color-accent` | `#2563EB` |
| `--color-bg` | `#FFFFFF` |
| `--color-card` | `#F8FAFC` |

Change these to instantly re-theme the entire site.

## Typography

Google Font **Poppins** (300–800 weights), loaded via `@import` in `style.css`. Swap the `@import` URL and `--font-primary` variable to use a different font.

## Features

- Sticky, glassmorphic header with scroll state
- Mobile hamburger navigation
- Animated stat counters
- Scroll-reveal animations (IntersectionObserver)
- Ripple-effect buttons
- FAQ accordion
- Gallery filter + lightbox with keyboard navigation
- Floating WhatsApp / Call / Back-to-top buttons
- Front-end form validation with success states (Appointment + Contact + Newsletter)
- Page loader animation
- SEO meta tags, Open Graph, Twitter Cards, and Schema.org markup
- Fully responsive: desktop, laptop, tablet, mobile

## Connecting Forms to a Backend

The appointment and contact forms currently show a front-end "success" confirmation only (see `assets/js/script.js`, section 11). To make them functional, replace the `data-form` submit handler with a `fetch()` call to your backend, form service (e.g. Formspree, Basin), or booking API.

## Browser Support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge). Uses CSS custom properties, `backdrop-filter`, and `IntersectionObserver` — all fall back gracefully or are near-universally supported.
