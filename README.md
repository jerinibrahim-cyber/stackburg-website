# Stack Burg — stackburg.com

The official Stack Burg website: the homepage and the QR digital menu, in one static site.

| URL | File | What it is |
|---|---|---|
| `https://stackburg.com/` | `public/index.html` | Homepage: 3D burger, launch countdown, what we serve, about, inauguration, contact |
| `https://stackburg.com/menu` | `public/menu.html` | Digital menu (page-flip book, 24 pages). Opened directly by the QR code |

Plain HTML, CSS and JavaScript. **There is no framework, no build step, no backend, no environment variables and no paid service.** Everything the pages need is in `public/`, including fonts and the three.js library, so the site makes no requests to other servers.

## Folder structure

```
public/                    ← deploy this folder
  index.html               homepage            → /
  menu.html                digital menu        → /menu
  404.html                 branded not-found page (also disables Cloudflare's SPA fallback)
  _headers                 caching + security headers for Cloudflare Pages
  robots.txt, sitemap.xml, site.webmanifest, favicon.ico
  assets/
    brand/                 logo, monogram, location QR
    fonts/                 self-hosted WOFF2 (Bowlby One, Poppins, Rubik, Pacifico)
    vendor/                three.module.min.js (r160) for the 3D burger
    menu/                  pageflip.js + all menu photos (WebP)
    icons/                 favicon, app icons
    og/                    social-sharing images (1200×630)
qr/                        print-ready QR codes for https://stackburg.com/menu (not deployed)
```

## Deploy: GitHub → Cloudflare Pages → stackburg.com

1. **Create a GitHub repo** (e.g. `stackburg-website`, private is fine) and push this folder:
   ```bash
   cd stackburg-website
   git init && git add . && git commit -m "Stack Burg website"
   git branch -M main
   git remote add origin https://github.com/<your-account>/stackburg-website.git
   git push -u origin main
   ```
2. **Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git**, pick the repo.
3. **Build settings**:

   | Setting | Value |
   |---|---|
   | Framework preset | `None` |
   | Build command | *(leave empty)* |
   | Build output directory | `public` |
   | Root directory | *(leave empty)* |
   | Environment variables | *none* |

4. **Save and Deploy.** You get a `*.pages.dev` preview URL in about a minute; check `/` and `/menu` there.
5. **Custom domain**: Pages project → *Custom domains* → *Set up a custom domain* → `stackburg.com`. If the domain's DNS is on Cloudflare this is one click; otherwise follow the CNAME instructions shown.
6. **www**: also add `www.stackburg.com` as a custom domain, then add a redirect (Rules → *Redirect Rules* → "Redirect from WWW to root") so `www.stackburg.com/*` goes to `https://stackburg.com/$1` with a 301.

Every push to `main` redeploys automatically. Pull requests and other branches get their own preview URLs.

## Routing (no config needed)

Cloudflare Pages serves `menu.html` at `/menu` and redirects `/menu.html` to `/menu`, so the QR URL works when typed, scanned or refreshed. All asset paths are absolute (`/assets/...`), so pages work from any URL. Because `404.html` exists, unknown URLs return a real 404 page instead of the homepage.

Menu deep links: `/menu#p15` opens page 15 (Burgers). The homepage "What we serve" cards use these.

## Preview locally

Use Wrangler, which reproduces Cloudflare's routing (including `/menu`):

```bash
npx wrangler pages dev public
```

A plain `python3 -m http.server` will work for `/` but not for `/menu` (it doesn't map extensionless URLs).

## Editing content

- **Menu items, prices, descriptions**: `public/menu.html`, inside `<template id="pages">`. Each `<div class="page">` is one page of the book. Momo flavour prices live in the `FL`/`PR` arrays near the bottom of the file.
- **Menu photos**: replace files in `public/assets/menu/img/` keeping the same names (WebP, ~400–900 px wide).
- **Homepage text**: `public/index.html`. The "What we serve" cards link to menu pages (`/menu#pN`); if you add or remove menu pages, update those numbers and the menu's Contents page (`data-go` values).
- **Launch countdown**: `index.html` counts down to 29 Nov 2026, 4:00 PM IST, then switches itself to "Now open" wording. Change the date in `Date.parse('2026-11-29T16:00:00+05:30')`.

## QR code for tables and print

`qr/stackburg-menu-qr.png` (1640 px, 300 dpi, with the SB monogram) and `qr/stackburg-menu-qr.svg` (vector) both point to `https://stackburg.com/menu`. They only work once the domain is live; test the `*.pages.dev` URL first if you need to print before then.
