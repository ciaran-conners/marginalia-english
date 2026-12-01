# Ciarán Conners — English coaching for tech professionals

Static site: online English coaching for engineers and tech professionals, based in Boston. No build step, no framework.

| Page | File | URL |
| --- | --- | --- |
| Home | `index.html` | `/` |
| Technical interview English | `technical-interview-english/index.html` | `/technical-interview-english/` |
| English for meetings | `english-for-meetings/index.html` | `/english-for-meetings/` |
| English for code reviews | `english-for-code-reviews/index.html` | `/english-for-code-reviews/` |
| English for 1:1s | `english-for-one-on-ones/index.html` | `/english-for-one-on-ones/` |

Clean URLs come from the directory structure. GitHub Pages serves `index.html` for a directory, so no router or redirects are needed.

All pages share `style.css` (the landing pages load it as `../style.css`). The small nav-toggle script is inlined in each page.

Every call to action uses the same Google Calendar booking link. To change it, search the repo for `calendar.app.google`.

The testimonials section in `index.html` is commented out until real client quotes are available. To turn it on, remove the comment wrapper and replace the placeholders.

Live at **https://ciaran-conners.github.io/marginalia-english/**

## SEO

- Each page has its own `<title>`, meta description, canonical URL, Open Graph tags and JSON-LD structured data. The home page has `ProfessionalService`, `Person` and `FAQPage`; the landing pages have `Service` and `BreadcrumbList`.
- `sitemap.xml` lists every page. Update `<lastmod>` when a page changes meaningfully, and add new pages to it.
- `robots.txt` allows everything and points to the sitemap.
- The FAQ JSON-LD in `index.html` repeats the visible FAQ text. Keep the two in sync.

## Switching to a custom domain

1. Buy the domain and add it under the repo's **Settings → Pages → Custom domain**. This creates a `CNAME` file. Enable **Enforce HTTPS** once the certificate is issued.
2. At your DNS provider, point the apex domain at GitHub Pages with A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, and add a `www` CNAME to `ciaran-conners.github.io`.
3. Find and replace `https://ciaran-conners.github.io/marginalia-english/` with `https://yourdomain.com/` across all files (HTML, `sitemap.xml`, `robots.txt`, this README).
4. In Google Search Console, add the new domain property and submit `https://yourdomain.com/sitemap.xml`.

## Deploying
GitHub Pages serves `main` from the repo root. Pushing to `main` redeploys automatically.
