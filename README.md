# TitanWorks Corporate Blog — Dark Classic WordPress Theme for Blogs and News

A dark, editorial **classic WordPress theme** for corporate blogs, newsrooms and publications. Fixed PHP templates, `theme.json` v3 design tokens, settings in the native Customizer, self-hosted fonts and no page builder.

**[Live demo](https://corporate-blog.titanworks.dev)** · **[Download v0.2.5](https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases/tag/v0.2.5)** · [Changelog](./CHANGELOG.md)

![TitanWorks Corporate Blog theme homepage with lead story carousel](./screenshots/home-desktop.png)

## Screenshots

| Latest stories and sticky header | Single article |
| --- | --- |
| ![Story cards with recent stories sidebar under the sticky header](./screenshots/home-scrolled-desktop.png) | ![Single article with byline, avatar and featured image](./screenshots/single-desktop.png) |

| Author archive | Footer |
| --- | --- |
| ![Author archive with avatar, bio and story count](./screenshots/author-desktop.png) | ![Footer with navigation, sections and theme credit](./screenshots/footer-desktop.png) |

| Mobile homepage |
| --- |
| <img src="./screenshots/home-mobile.png" alt="Mobile homepage at 390 px width" width="300"> |

Screenshots use demo content that is not included in the theme.

## Features

**Templates**

- Front page, posts index, single post, page, category, tag, author, date, search, 404 and attachment templates.
- **Full Width** and **Landing (No Title)** page templates.

**Homepage**

- Lead story carousel with 2 to 6 slides, from sticky posts, latest posts or one category. Autoplay is off by default.
- Category strip, latest stories grid (4, 6 or 8 posts), recent stories sidebar and up to three category sections.

**Articles**

- Reading time, updated date, table of contents on long posts, author bio, related stories and previous/next cards.
- Share links (X, Facebook, LinkedIn, email, copy link) without third-party scripts.
- Reading progress bar and back-to-top button.

**Customizer** (Appearance → Customize → Editorial theme settings)

- Sticky header, accent color, three dark background tones, container width, body text size and headline weight.
- Card style (minimal, framed or elevated), announcement bar, social links, labels and footer text.
- The footer credit link to this repository is optional and can be turned off.

**Accessibility, privacy and SEO**

- Skip link, keyboard-operable menus and submenus, search dialog, reduced-motion support and an RTL stylesheet.
- Barlow and Figtree fonts are bundled (Latin and Latin Extended). The theme loads no remote fonts or analytics.
- Accent colors that are too dark for the background fall back to the default amber.
- The theme adds no meta description, Open Graph or schema markup of its own, so an SEO plugin can handle those.

**Small front-end assets:** about 7.6 KB of CSS and 2.4 KB of JavaScript (gzipped), plus fonts.

## Requirements

| | |
| --- | --- |
| WordPress | 6.8 or newer (tested up to 7.2) |
| PHP | 8.3 or newer |
| License | GPL-2.0-or-later |

The interface is in English and translation-ready (text domain `titanworks-corporate-blog`).

## Installation

1. Download [`titanworks-corporate-blog-0.2.5.zip`](./releases/0.2.5/titanworks-corporate-blog-0.2.5.zip). Use this file, not GitHub's "Source code" archive.
2. In WordPress, go to **Appearance → Themes → Add New Theme → Upload Theme**.
3. Select the ZIP, click **Install Now**, then **Activate**.
4. Open **Appearance → Customize** to set menus (**Primary** and **Footer**) and the theme settings.

With WP-CLI:

```sh
wp theme install https://github.com/wordpress-titanworks/titanworks-corporate-blog-theme/releases/download/v0.2.5/titanworks-corporate-blog-0.2.5.zip --activate
```

## License

[GNU General Public License v2.0 or later](./LICENSE). Bundled fonts use the SIL Open Font License 1.1.
