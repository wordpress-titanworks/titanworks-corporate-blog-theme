# TitanWorks Corporate Blog Theme

A fast, accessible, subject-neutral **classic WordPress theme** for corporate blogs, digital newsrooms, and editorial publications. Built with clean PHP templates, `theme.json` v3 design tokens, and native WordPress Customizer controls—with zero page-builder bloat and zero external font requests.

> **Current Status (`v0.1.0`):** Initial public prototype release featuring the homepage, category/archive layout, and single article experience. Additional templates and full readiness checks are in active development.

## Why TitanWorks Corporate Blog Theme?

- **Classic WordPress Architecture:** Fixed, art-directed PHP templates paired with `theme.json` v3 for consistent typography, spacing, and color tokens between the front end and the WordPress block editor.
- **Native Customizer Controls:** Configure site branding, accent color, homepage sections, and optional reading features in **Appearance → Customize** with live preview.
- **SEO-Ready Semantic Structure:** Clean heading hierarchy, visible author bylines and published/updated `<time>` elements, and native WordPress archive/post URLs—built to pair cleanly with **Rank Math Free** without emitting duplicate metadata or schema.
- **Accessibility First:** Keyboard-operable navigation, accessible search overlay, visible focus states, and a manually controlled lead carousel (no forced autoplay).
- **Self-Hosted Typography & Lean Assets:** All fonts are bundled locally for privacy and fast rendering—no third-party Google Fonts or external tracking scripts.
- **Translation Ready:** Uses standard WordPress i18n (`titanworks-corporate-blog-theme` text domain) so all theme-owned visitor strings can be translated or customized.

## Requirements & Compatibility

| Requirement | Supported Version |
| --- | --- |
| **WordPress** | 6.8 minimum (tested on 7.2) |
| **PHP** | 8.3 minimum (tested on 8.6) |
| **License** | GPL-2.0-or-later |

## Quick Installation

Download a ready-to-install WordPress theme ZIP directly from this repository—no build step required:

1. Download the latest `titanworks-corporate-blog-theme-<version>.zip` from **[GitHub Releases](https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases)** or the [`releases/`](./releases) directory (e.g., [`releases/0.1.0/titanworks-corporate-blog-theme-0.1.0.zip`](./releases/0.1.0/titanworks-corporate-blog-theme-0.1.0.zip)).
2. In your WordPress Admin, navigate to **Appearance → Themes → Add New → Upload Theme**.
3. Select the ZIP file, click **Install Now**, and click **Activate**.
4. Open **Appearance → Customize** to set your logo, accent color, menus, and homepage sections.

### Install via WP-CLI

```sh
wp theme install https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases/download/v0.1.0/titanworks-corporate-blog-theme-0.1.0.zip --activate
```

## Documentation & Changelog

- **Release History:** See [CHANGELOG.md](./CHANGELOG.md) for versioned release notes.
- **Editor Guide:** Included inside the theme package at `docs/EDITOR-GUIDE.md`.

## License

Licensed under the [GNU General Public License v2.0 or later](./LICENSE).
