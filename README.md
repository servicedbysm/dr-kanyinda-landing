# Dr. Nathan Kanyinda — Landing Page

A clean, minimalist, mobile-first static landing page for an oculoplastic practice.

## Files
- `index.html` — page structure and copy
- `styles.css` — styling (edit CSS variables at top to rebrand)
- `script.js` — small enhancements (year, smooth scroll)

## Placeholders to replace
Search for `{{...}}` tokens in `index.html` and replace with your real details:

| Token | Replace with |
|---|---|
| `{{PHONE}}` | Phone number in tel: format, e.g. `+15551234567` |
| `{{PHONE_DISPLAY}}` | Human-readable phone, e.g. `(555) 123-4567` |
| `{{EMAIL}}` | Email address |
| `{{ADDRESS}}` | Street address |
| `{{CITY_STATE_ZIP}}` | City, State ZIP |
| `{{HOURS}}` | Office hours (use `<br>` for line breaks) |

## Customize branding
- **Colors**: edit the CSS variables in `:root` inside `styles.css`
- **Logo/photo**: replace the `NK` brand mark in the header with an `<img>` tag\n- **Doctor photo**: replace the `.photo-placeholder` div in the About section with an `<img>` tag (e.g. `<img src="dr-kanyinda.jpg" alt="Dr. Nathan Kanyinda" />`)
- **Copy**: edit text directly in `index.html`

## Deploy (static hosting)
Upload the three files to any static host:
- Netlify / Vercel / GitHub Pages / Cloudflare Pages
- Or any web server (no build step required)

## Notes
- No frameworks or build tools — pure HTML/CSS/JS.
- Click-to-call (`tel:`) and click-to-email (`mailto:`) work on mobile and desktop.
- Accessible, semantic HTML with responsive layout.
- Respects `prefers-reduced-motion`.
