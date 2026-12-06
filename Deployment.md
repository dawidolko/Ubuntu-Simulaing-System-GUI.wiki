# Deployment

The live site is https://ubuntu.dawidolko.pl. The domain is in [`CNAME`](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/CNAME) and in the `homepage` field of `package.json`.

## How it is published

There is no GitHub Actions workflow (`.github/` holds only `FUNDING.yml` and an issue template). Instead, the repository root contains a committed copy of the static export: `index.html`, `404.html`, `_next/`, `robots.txt`, `sitemap.xml` and an empty `.nojekyll` (so GitHub Pages serves the `_next` folder). This layout matches GitHub Pages serving the branch root.

To update the live site:

1. `npm run build` (writes the export to `out/`, which is git-ignored).
2. Copy the contents of `out/` over the files at the repository root and commit them.

No script automates step 2.

## Environment variables

All are `NEXT_PUBLIC_*`, so they are inlined into the client bundle at build time.

| Name | Used in | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_USER_ID` | `components/apps/gedit.js` | EmailJS public key for the contact form |
| `NEXT_PUBLIC_SERVICE_ID` | `components/apps/gedit.js` | EmailJS service ID |
| `NEXT_PUBLIC_TEMPLATE_ID` | `components/apps/gedit.js` | EmailJS template ID |
| `NEXT_PUBLIC_TRACKING_ID` | `pages/index.js` | Google Analytics 4 measurement ID; analytics is skipped when it is empty |

There is no `.env.example` in the repository.
