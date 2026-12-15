# PixleSoft website

Static website for www.pixlesoft.com. Plain HTML, CSS and JavaScript with no build step.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site (markup, styles and scripts) |
| `pixlesoft-logo.png` | Full logo used in the header and footer |
| `pixlesoft-mark.png` | Heart mark used in the mobile menu and as the favicon |
| `render.yaml` | Render Blueprint: free static site with the custom domain |

## Hosting

Hosted on Render as a free Static Site.

- Build command: `echo "No build step - plain HTML"`
- Publish directory: `.`
- Custom domain: `www.pixlesoft.com` (Render redirects `pixlesoft.com` to it)

Every push to `main` redeploys the site automatically.

## DNS (GoDaddy)

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `216.24.57.1` |
| CNAME | `www` | `pixelsoft-website.onrender.com` (use the exact `.onrender.com` address Render shows) |

Remove any `AAAA` records for `@` or `www`.

## Before going live

- Replace placeholder copy, phone number, email and office addresses in `index.html`.
- The contact form is a demo. Connect it to a form service (for example Formspree) to receive enquiries.

To preview locally, open `index.html` in a browser.
