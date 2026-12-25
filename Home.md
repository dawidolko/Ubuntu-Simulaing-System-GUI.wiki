# Ubuntu Desktop Portfolio

![Ubuntu Desktop Portfolio: a picture of the project above a band with its logo, its name and ubuntu.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Ubuntu-Simulaing-System-GUI/images/banner.jpg)

A portfolio site shaped like the Ubuntu 20.04 desktop, built with Next.js and Tailwind CSS. It boots, shows a lock screen, and then a GNOME-style desktop with a dock on the left, a top bar, draggable windows and right-click menus. Each desktop application is an entry in [`apps.config.js`](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/apps.config.js) with its icon, title and the component that renders it.

The site is exported to static files. It is not affiliated with Canonical or Ubuntu.

**Live demo:** https://ubuntu.dawidolko.pl

## Credits

This repository is an adaptation of [vivek9patel.github.io](https://github.com/vivek9patel/vivek9patel.github.io) by [Vivek Patel](https://github.com/vivek9patel), released under the MIT licence. The [LICENSE](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/LICENSE) keeps both notices (Copyright (c) 2020 vivek9patel, Copyright (c) 2024 dawidolko).

According to [`CREDITS.md`](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/CREDITS.md) and the commit history, this fork:

- renamed and edited the original `components/apps/vivek.js` as `components/apps/dawidolko.js` and replaced the bio and CV
- adapted the content, styling and applications
- added an accessibility panel, reduced-motion support, `sitemap.xml`, and delayed analytics loading until after the page loads

Icons come from the [Yaru](https://github.com/ubuntu/yaru) theme (CC BY-SA 4.0) and the Ubuntu font is under the Ubuntu Font Licence; see `CREDITS.md`.

## Features

- Boot screen, lock screen and shutdown, remembered in `localStorage`
- GNOME-style dock, "show applications" grid, top bar with status menu and clock
- Draggable windows (`react-draggable`) and desktop context menus
- Apps from `apps.config.js`: Google Chrome, Calc, About dawidolko, Visual Studio Code, Terminal, Spotify, Settings, Trash, Contact Me (gedit)
- Terminal with simulated commands (`cd`, `ls`, `pwd`, `echo`, `clear`, `exit`, `sudo`, and commands that open apps)
- Calculator that evaluates expressions with `expr-eval`
- Contact form (gedit) that sends through EmailJS from the browser
- Wallpaper choice in Settings, saved in `localStorage`
- Optional Google Analytics 4 via `react-ga4`

![Ubuntu Desktop Portfolio on a desktop screen](https://raw.githubusercontent.com/dawidolko/Ubuntu-Simulaing-System-GUI/main/docs/readme/desktop.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | Next.js 13 (`next export`), React 18 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Windows / menus | `react-draggable`, `react-onclickoutside`, jQuery 3 |
| Apps | `expr-eval` (calculator), `@emailjs/browser` (contact form) |
| Analytics | `react-ga4` |

## Related projects

Four desktop-simulator portfolios share this idea: [Windows](https://github.com/dawidolko/Windows-Simulaing-System-GUI), Ubuntu (this repo), [macOS](https://github.com/dawidolko/Macos-Simulaing-System-GUI) and [Deepin Linux](https://github.com/dawidolko/Linux-Simulaing-System-GUI).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
