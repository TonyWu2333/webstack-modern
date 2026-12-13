<div align="center">

<img src="assets/images/favicon.svg" width="88" alt="WebStack Modern logo">

# WebStack Modern

**A beautified, modernized [WebStack](https://github.com/WebStackPage/WebStackPage.github.io) — the classic static link-navigation page, now with a fresh look, instant search, dark mode and a single `config.yml`.**

[![Live Demo](https://img.shields.io/badge/demo-nav.tonywu.top-6366f1?style=flat-square&logo=googlechrome&logoColor=white)](https://nav.tonywu.top/)
[![GitHub stars](https://img.shields.io/github/stars/TonyWu2333/webstack-modern?style=flat-square&logo=github&color=f5b301)](https://github.com/TonyWu2333/webstack-modern/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/TonyWu2333/webstack-modern?style=flat-square&logo=github)](https://github.com/TonyWu2333/webstack-modern/network/members)
[![Last commit](https://img.shields.io/github/last-commit/TonyWu2333/webstack-modern?style=flat-square)](https://github.com/TonyWu2333/webstack-modern/commits/main)
[![License: MIT](https://img.shields.io/github/license/TonyWu2333/webstack-modern?style=flat-square&color=22c55e)](LICENSE)

[**Live Demo**](https://nav.tonywu.top/) · [Quick Start](#-quick-start) · [Editing Links](#-editing-links) · [Deploy](#-deploy)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/desktop-dark.png">
  <img src="docs/screenshots/desktop-light.png" alt="WebStack Modern screenshot" width="100%">
</picture>

</div>

## ✨ Highlights

- 🎨 **Modern look**: rounded cards, a pill-style sidebar, a frosted sticky top bar, and section headings with icons and link counts.
- 🔍 **Instant search**: filter by name, description or URL, with matches highlighted. `⌘K` / `Ctrl+K` focuses the box, `Enter` opens the first result, `Esc` clears.
- 🌗 **Dark mode**: follows your system setting, and there is a toggle that remembers your choice.
- 🪄 **Smooth motion**: cards scroll in one after another, a spotlight follows the cursor across cards, sidebar submenus ease open, and the sidebar highlights the section you're reading. All of it respects `prefers-reduced-motion`.
- 📝 **One config file**: every link lives in `config.yml`. No more hand-editing ~4,300 lines of HTML.
- 📱 **Responsive**: works on phones, tablets and wide screens.
- ⚡ **Fast and clean**: system font stack (no Google Fonts, so it loads quickly in mainland China), content-hashed assets cached for a year, and no third-party analytics, ads or referral links.
- 🔎 **SEO-ready**: crawlable links, canonical URL, Open Graph, JSON-LD, plus a generated `robots.txt` and `sitemap.xml`.

## 📸 Screenshots

<table>
  <tr>
    <th>Light</th>
    <th>Dark</th>
  </tr>
  <tr>
    <td><img src="docs/screenshots/desktop-light.png" alt="Light theme"></td>
    <td><img src="docs/screenshots/desktop-dark.png" alt="Dark theme"></td>
  </tr>
</table>

<details open>
<summary><b>Instant search</b>: type to filter, with matches highlighted</summary>
<br>
<img src="docs/screenshots/search.png" alt="Search results for “ai” with highlighted matches">
</details>

<details open>
<summary><b>Mobile</b></summary>
<br>
<p align="center">
  <img src="docs/screenshots/mobile-light.png" alt="Mobile, light theme" width="260">
  &nbsp;&nbsp;
  <img src="docs/screenshots/mobile-dark.png" alt="Mobile, dark theme" width="260">
</p>
</details>

## 🆚 What's different from the original WebStack

| | Original WebStack | WebStack Modern |
|---|---|---|
| Editing links | Hand-edit ~4,300 lines of HTML | Edit one `config.yml` |
| Look | 2017 Xenon admin style | Rounded cards, pill sidebar, frosted sticky top bar, icon headings with link counts |
| Motion | Basic hover lift | Staggered scroll-in, cursor spotlight on cards, eased sidebar submenu open/close, scrollspy highlighting |
| Search | — | Instant filter by name, description or URL with highlighted matches; `⌘K` / `Ctrl+K` to focus, `Enter` opens the first result, `Esc` clears |
| Dark mode | — | Follows the system, with a manual toggle (remembered) |
| Logo | Image only | Text logo from config, or your own image |
| Fonts | Google Fonts (slow in mainland China) | System font stack |
| Third-party code | Author's Baidu/Google analytics, AdSense, referral links | Removed |

The link collection in this repo is my own (migrated from [TonyWu2333/navigate](https://github.com/TonyWu2333/navigate)). Replace it with yours in `config.yml`.

## 🚀 Quick Start

**Requirements:** Node.js 18+

```bash
git clone https://github.com/TonyWu2333/webstack-modern.git
cd webstack-modern
npm install
npm run build      # renders config.yml into dist/
npx serve dist     # preview at http://localhost:3000
```

## 📝 Editing Links

Everything is in [`config.yml`](config.yml):

```yaml
nav:
  - name: 常用推荐          # top-level category
    icon: linecons-star
    links:
      - title: GitHub
        url: https://github.com/
        logo: github.png    # file in assets/images/logos/, or a full image URL
        desc: 代码托管平台
  - name: 常用工具
    icon: linecons-diamond
    children:               # second-level categories
      - name: 在线工具
        badge: Hot          # optional label in the sidebar
        links: [...]
```

- `title` and `url` are required. `desc` and `logo` are optional; a missing or broken logo falls back to `default.png`.
- To add a logo, drop the image into `assets/images/logos/` and use its filename.
- Sidebar icons: see the class names in `assets/css/fonts/linecons/css/linecons.css`.
- Site settings are under `site:`: title, name or logo, site URL (used for SEO), top-bar links, footer, and extra `<head>` HTML such as your own analytics.
- Accent colors: `--accent` / `--accent-2` at the top of `assets/css/modern.css`.

## 🚢 Deploy

### Vercel (recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FTonyWu2333%2Fwebstack-modern)

Click the button, or import the repo in Vercel. `vercel.json` already sets the build command (`npm run build`) and the output directory (`dist`), so no extra configuration is needed. Every push redeploys automatically.

### Anywhere else

Run `npm run build` and upload the `dist/` folder to any static host: GitHub Pages, Netlify, Cloudflare Pages, Nginx, and so on.

## 📁 Project Layout

```text
webstack-modern/
├── config.yml          # site settings and all links
├── template.html       # page skeleton
├── build.js            # renders config.yml into dist/index.html (+ robots.txt, sitemap.xml)
├── vercel.json         # Vercel build settings and asset caching
└── assets/
    ├── css/modern.css  # the modern skin
    ├── js/modern.js    # search, dark mode, motion, scrollspy
    └── ...             # original WebStack / Xenon assets, untouched
```

## 🙏 Credits

Based on [WebStack](https://github.com/WebStackPage/WebStackPage.github.io) by Viggo (MIT), built on the Xenon admin template.

## 🤝 Friends

- [LINUX DO](https://linux.do/): thanks to the LINUX DO community for the support.

## ⭐ Star History

<a href="https://star-history.com/#TonyWu2333/webstack-modern&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=TonyWu2333/webstack-modern&type=Date&theme=dark">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=TonyWu2333/webstack-modern&type=Date">
  </picture>
</a>

## 📄 License

[MIT](LICENSE)
