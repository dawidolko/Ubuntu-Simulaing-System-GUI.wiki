# Architecture

## Folder structure

```text
Ubuntu-Simulaing-System-GUI/
├── apps.config.js            # list of desktop applications
├── pages/
│   ├── index.js              # Meta + Ubuntu, starts GA4 if NEXT_PUBLIC_TRACKING_ID is set
│   ├── _app.js, _document.js # Tailwind and global CSS, HTML document
│   └── 404.js
├── components/
│   ├── ubuntu.js             # top-level state: boot, lock, shutdown, wallpaper
│   ├── screen/               # booting_screen, lock_screen, desktop, navbar, side_bar, all-applications
│   ├── base/                 # window.js (window chrome), ubuntu_app.js, side_bar_app.js
│   ├── apps/                 # chrome, calc, dawidolko (about), vscode, terminal, spotify, settings, trash, gedit, todoist
│   ├── context menus/        # desktop and default right-click menus
│   ├── util components/      # clock, status, status_card, background-image, small_arrow
│   └── SEO/Meta.js           # title, description, canonical, Open Graph, JSON-LD
├── styles/                   # global CSS
├── public/                   # fonts, images, Yaru theme icons, files, a11y panel, robots.txt, sitemap.xml
├── scripts/finish-export.mjs # removes an invalid crossorigin attribute from the exported HTML
├── tailwind.config.js, postcss.config.js
└── index.html, 404.html, _next/, .nojekyll, CNAME   # committed copy of the static export
```

`components/apps/todoist.js` exists but is not listed in `apps.config.js`.

## Main modules

- **`apps.config.js`** exports an array of apps. Each has `id`, `title`, `icon`, `disabled`, `favourite` (shown in the dock), `desktop_shortcut` and `screen` (a function that renders the app).
- **`components/ubuntu.js`** decides what is on screen: booting screen, lock screen, shutdown or desktop. It stores `booting_screen`, `screen-locked`, `shut-down` and `bg-image` in `localStorage`.
- **`components/screen/desktop.js`** reads the app list, renders the dock, desktop shortcuts and open windows, and tracks which windows are focused, minimised or closed.
- **`components/base/window.js`** is the draggable window frame.

## Flow

```mermaid
flowchart LR
  A[pages/index.js] --> B[components/ubuntu.js]
  B -->|first visit| C[Booting screen]
  B -->|locked| D[Lock screen]
  B -->|unlocked| E[Desktop]
  E -->|reads| F[apps.config.js]
  E --> G[Window with app screen]
  G -->|Contact Me| H[EmailJS API]
  B <-->|state| I[(localStorage)]
```
