# Getting Started

## Prerequisites

- Node.js `>=16.x` (from `engines` in `package.json`)
- npm (the README uses npm) or Yarn (a `yarn.lock` is committed; there is no `package-lock.json`)

## Clone and install

```bash
git clone https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI.git
cd Ubuntu-Simulaing-System-GUI
npm install
```

## Optional environment variables

Create `.env.local` (git-ignored) if you want the contact form or analytics to work:

```bash
NEXT_PUBLIC_USER_ID=your-emailjs-public-key
NEXT_PUBLIC_SERVICE_ID=your-emailjs-service-id
NEXT_PUBLIC_TEMPLATE_ID=your-emailjs-template-id
NEXT_PUBLIC_TRACKING_ID=your-ga4-measurement-id
```

Everything else works without them. See [[Deployment]] for what each one does.

## Scripts

From [`package.json`](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/package.json):

```bash
npm run dev     # next dev (http://localhost:3000)
npm run build   # next build && next export && node scripts/finish-export.mjs  -> out/
npm start       # next start
```

There is no separate `export` script; the export runs inside `build`. There are no test or lint scripts.

<img src="https://raw.githubusercontent.com/dawidolko/Ubuntu-Simulaing-System-GUI/main/docs/readme/mobile.webp" alt="Ubuntu Desktop Portfolio on a phone" width="300">
