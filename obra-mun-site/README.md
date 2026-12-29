# Obra MUN 2027 website starter

A lightweight, responsive, multi-page static website built with HTML, CSS, and vanilla JavaScript.

## Run locally
Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish
The site is structured so folder URLs resolve to each folder's `index.html` (for example `/about/`, not `/about/index.html`). It can be deployed to GitHub Pages, Cloudflare Pages, or Netlify. For GitHub Pages, use a custom domain or configure the project-site base path if deploying under `username.github.io/repository/`.

## Before launch — replace these placeholders
- Confirm the official conference name/abbreviation and exact one-day date (currently planned for August–September 2027).
- Confirm the venue, arrival instructions, school visitor rules, and accessibility arrangements.
- Publish the General Assembly, specialized, and crisis committee roster; replace provisional committee cards and add committee pages/background guides.
- Replace generic Google Forms links on the Position Papers page with committee-specific form URLs.
- Replace the registration Google Form placeholder with the iframe embed URL.
- Replace the Stripe placeholder with a Stripe-hosted checkout/payment link. Do not collect card details on this site.
- Confirm fees, deadlines, refund policy, food arrangements, guest speakers, awards, and candygram details.
- Replace the contact email and add approved social links.
- Replace the abstract image placeholders with licensed conference/school photography. Keep images compressed (WebP/AVIF where practical) and provide descriptive alt text.
- Obtain host-school approval for the Code of Conduct, safeguarding/reporting process, and use of school branding.

## Visual assets
- `assets/images/favicon.svg` — custom monogram favicon.
- `assets/images/social-card.jpg` — Open Graph / social sharing preview image.
- Image blocks are CSS placeholders; replace them with `<img>` elements or background images when photography is ready.

## Notes
The working brand is **OBRA MUN**. Change it globally if the conference adopts a different official name. The conference is planned as a one-day event in August–September 2027. The exact date remains provisional; do not publish a specific date until approved. The intended audience is Texas high schools.
