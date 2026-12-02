# Ciarán Conners — English coaching for tech professionals

Static site with two variants on one domain, based in Boston. No build step, no framework.

- **English coaching for tech professionals** (the home page and its landing pages).
- **Student tutoring** (`tutoring/`): college application essays, SAT Reading and Writing, and history for high school students. **Not deployed yet.** `_config.yml` excludes it from GitHub Pages until it moves to its own domain. It isn't linked from the English coaching pages or listed in `sitemap.xml`.

| Page | File | URL |
| --- | --- | --- |
| Home | `index.html` | `/` |
| Technical interview English | `technical-interview-english/index.html` | `/technical-interview-english/` |
| English for meetings | `english-for-meetings/index.html` | `/english-for-meetings/` |
| English for code reviews | `english-for-code-reviews/index.html` | `/english-for-code-reviews/` |
| English for 1:1s | `english-for-one-on-ones/index.html` | `/english-for-one-on-ones/` |
| Student tutoring (not deployed) | `tutoring/index.html` | n/a |

Clean URLs come from the directory structure. GitHub Pages serves `index.html` for a directory, so no router or redirects are needed.

All pages share `style.css` (the landing pages load it as `../style.css`). The small nav-toggle script is inlined in each page.

Every call to action uses the same Google Calendar booking link. To change it, search the repo for `calendar.app.google`.

The testimonials section in `index.html` is commented out until real client quotes are available. To turn it on, remove the comment wrapper and replace the placeholders.

Live at **https://techenglishcoach.com/** (registered at Porkbun; the old `ciaran-conners.github.io/marginalia-english/` address redirects here)

## SEO

- Each page has its own `<title>`, meta description, canonical URL, Open Graph tags and JSON-LD structured data. The home page has `ProfessionalService`, `Person` and `FAQPage`; the landing pages have `Service` and `BreadcrumbList`; `/tutoring/` has its own `ProfessionalService`, `BreadcrumbList` and `FAQPage`.
- `sitemap.xml` lists every page. Update `<lastmod>` when a page changes meaningfully, and add new pages to it.
- `robots.txt` allows everything and points to the sitemap.
- The FAQ JSON-LD in `index.html` repeats the visible FAQ text. Keep the two in sync.

## Custom domain

The site is served at `techenglishcoach.com`, registered at Porkbun.

- The `CNAME` file in the repo root holds the domain. Don't delete it, or GitHub Pages falls back to the github.io address.
- DNS at Porkbun: four A records on the apex (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and a `www` CNAME to `ciaran-conners.github.io`.
- **Enforce HTTPS** is on under the repo's **Settings → Pages**.
- All canonical, Open Graph, JSON-LD, sitemap and robots URLs use `https://techenglishcoach.com/`.

## Deploying
GitHub Pages serves `main` from the repo root. Pushing to `main` redeploys automatically.
