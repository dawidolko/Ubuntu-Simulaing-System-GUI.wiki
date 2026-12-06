# FAQ

### `npm run export` does not exist. How do I get static files?

Run `npm run build`. It already runs `next build`, `next export` and `scripts/finish-export.mjs`, and writes the result to `out/`. The README's `export` command is not in `package.json`.

### I changed the code but the live site did not change.

The live site is served from the committed export at the repository root, not from `out/`. After building, copy `out/` to the root and commit. See [[Deployment]].

### The contact form does not send.

It needs `NEXT_PUBLIC_USER_ID`, `NEXT_PUBLIC_SERVICE_ID` and `NEXT_PUBLIC_TEMPLATE_ID` at build time. They are not in the repo.

### How do I skip the boot screen or reset the lock screen?

The state lives in `localStorage` keys `booting_screen`, `screen-locked`, `shut-down` and `bg-image`. Clear site data in the browser to start over.

### How do I add an app to the dock?

Add an entry to `apps.config.js` with a `screen` function, and set `favourite: true` for the dock or `desktop_shortcut: true` for a desktop icon. `components/apps/todoist.js` is an example of a component that exists but is not registered.

### Is there a web app manifest?

No. The README says "SEO and PWA ready", but the repository has no manifest file; `components/SEO/Meta.js` only sets meta tags, a canonical URL and JSON-LD.

### Which Node version and package manager?

`engines` asks for Node `>=16.x`. Only `yarn.lock` is committed, while the README uses npm; either works, but npm will not use a lock file.

### Can I reuse the icons and wallpapers under MIT?

Not all of them. Yaru icons are CC BY-SA 4.0, the Ubuntu font has its own licence, two wallpapers are Canonical's, and some wallpapers from the original project have no recorded source. See `CREDITS.md`.
