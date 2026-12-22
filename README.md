# TitanWorks Corporate Blog Theme — Classic WordPress Theme for Corporate Blogs & News

A fast, accessible, subject-neutral **classic WordPress theme** for corporate blogs, digital newsrooms, and editorial publications. Built with complete PHP templates, `theme.json` v3 design tokens, and rich native WordPress Customizer controls—with zero page-builder bloat, zero tracking scripts, and zero external font requests.

> **Live Demo:** [corporate-blog.titanworks.dev](https://corporate-blog.titanworks.dev)  
> **Latest Release (`v0.2.4`):** Fixed multi-level dropdown navigation, `wp_page_menu` fallback rendering (WordPress Playground & Theme Unit Test ready), scrollable mobile menu drawer, and `sticky_or_latest` hero carousel backfill. Built on `v0.2.3` WordPress.org compliance (**0 `REQUIRED` errors** in Theme Check, **0 axe-core WCAG 2.2 AA violations** and **0 overflows** across desktop & mobile edge cases), default-off lead carousel autoplay, and **100/100/100** Lighthouse Performance/Accessibility/Best Practices.

## Screenshots

| Homepage (Desktop) | Sticky Header & Framed Cards |
| --- | --- |
| ![Homepage desktop](./screenshots/home-desktop.png) | ![Scrolled sticky header and framed editorial cards](./screenshots/home-scrolled-desktop.png) |

| Single Article | Author Archive |
| --- | --- |
| ![Single article view](./screenshots/single-desktop.png) | ![Author archive with avatar and bio](./screenshots/author-desktop.png) |

| Multi-Column Footer | Mobile (`390 px`) |
| --- | --- |
| ![Footer with navigation, sections, and nofollow credit](./screenshots/footer-desktop.png) | ![Mobile homepage layout](./screenshots/home-mobile.png) |

## Key Features

- **Complete Classic WordPress Hierarchy:** Fixed, art-directed PHP templates for `front-page.php`, `home.php`, `single.php`, `page.php`, **Full Width** and **Landing (No Title)** page templates, `category.php`, `tag.php`, `author.php`, `date.php`, `search.php`, `404.php`, and `attachment.php`.
- **Rich Native Customizer Controls:** Configure every layout and editorial detail in **Appearance → Customize → Editorial theme settings**:
  - **Header & layout:** sticky navigation bar, accent hairline, header date/tagline toggles, container width (`1200`/`1320`/`1440 px`).
  - **Colors & surface:** WCAG contrast-checked accent color + dark background tone presets (`Obsidian`, `Charcoal`, `Midnight`).
  - **Typography:** base body size (`15`/`16`/`17 px`) and display headline weight (`600`/`700`).
  - **Homepage sections:** lead carousel toggle & slide count (`2`–`4`), **Explore sections** category strip, latest grid count (`4`/`6`/`8`), sidebar toggle, and up to 3 category sections.
  - **Articles & cards:** card framing styles (`Minimal`, `Framed`, `Elevated`), excerpt/reading-time/updated-date/share-bar/prev-next/related/author-bio/TOC toggles, and optional `titanworks.dev` footer credit (`rel="nofollow"`).
- **SEO-Ready Semantic Structure:** Clean heading order, visible author avatars/bylines and published/updated `<time>` elements, `nofollow` footer credit option, and native WordPress URLs—built to pair cleanly with **Rank Math Free** without duplicate metadata or schema.
- **Accessibility & RTL Ready:** Keyboard-operable navigation, search `<dialog>`, manually controlled lead carousel with `01 / 04` counter, skip link, in-content link underlines, long-word wrapping, and automatic RTL stylesheet loading (`build/index-rtl.css`). Passed axe-core (`wcag2a`/`2aa`/`21a`/`21aa`/`22aa`) with zero violations across verified desktop and mobile templates.
- **Self-Hosted Typography & Lean Assets:** Bundled OFL-licensed `Barlow` and `Figtree` WOFF2 fonts with Latin & Latin-Extended subsets—no Google Fonts or external CDN requests (`index.css` ~29.6 KiB, `index.js` ~3.0 KiB).
- **Translation Ready:** Full gettext support (`titanworks-corporate-blog` text domain) with generated POT file.

## Requirements & Compatibility

| Requirement | Supported Version |
| --- | --- |
| **WordPress** | 6.8 minimum (tested on 7.2) |
| **PHP** | 8.3 minimum (tested on 8.6) |
| **Theme Check** | 0 `REQUIRED` errors (`theme-check` 20260901) |
| **License** | GPL-2.0-or-later |

## Quick Installation

Download a ready-to-install WordPress theme ZIP directly from this repository—no build step required:

1. Download [`releases/0.2.4/titanworks-corporate-blog-0.2.4.zip`](./releases/0.2.4/titanworks-corporate-blog-0.2.4.zip) or grab it from **[GitHub Releases](https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases)**.
2. In your WordPress Admin, navigate to **Appearance → Themes → Add New → Upload Theme**.
3. Select the ZIP file, click **Install Now**, and click **Activate**.
4. Open **Appearance → Customize → Editorial theme settings** to configure your sticky header, accent color, surface tone, menus, and homepage sections.

### Install via WP-CLI

```sh
wp theme install https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases/download/v0.2.4/titanworks-corporate-blog-0.2.4.zip --activate
```

## Documentation & Changelog

- **Release History:** See [CHANGELOG.md](./CHANGELOG.md) for versioned release notes.
- **Editor Guide:** Included inside the theme package at `docs/EDITOR-GUIDE.md`.

## License

Licensed under the [GNU General Public License v2.0 or later](./LICENSE).
