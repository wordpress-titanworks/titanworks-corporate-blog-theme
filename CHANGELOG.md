# Changelog

## Unreleased

## [0.2.2] - 2026-12-20

- Fixed empty **Latest stories** section on small sites (1–4 published posts) where excluding carousel post IDs left zero results; now falls back automatically to displaying the latest published posts.

## [0.2.1] - 2026-12-20

- Fixed lead carousel ordering so newest articles always display first (`orderby => date`, `order => DESC`).
- Added lead carousel autoplay (on by default, toggleable in Customizer), an animated `3px` amber progress loader track along the bottom edge of the slider, an accessible Pause/Play button, hover/focus pause, and `prefers-reduced-motion` handling.
- Added Customizer controls under **Homepage sections** for carousel source (`Sticky posts`, `Latest posts`, or `Specific category`), carousel category, slide count (`2`–`6`), autoplay speed (`4`–`10` seconds), and **Latest stories** category filter.
- Performance optimizations: removed the empty header-only `style.css` HTTP request, added `defer` loading strategy on `build/index.js`, preloaded critical self-hosted WOFF2 fonts (`Figtree` variable & `Barlow` 700), and restricted eager/`fetchpriority="high"` image loading to the first carousel slide only.
- Verified Lighthouse **100 Performance / 100 Accessibility / 100 Best Practices** (mobile `LCP 1.8s`, `CLS 0`; desktop `LCP 0.5s`, `CLS 0`, `TBT 0ms`) with LiteSpeed Cache `7.9.5` active locally.

## [0.2.0] - 2026-12-19

- Completed the WordPress template hierarchy with `page.php`, `page-templates/full-width.php`, `page-templates/landing.php`, `author.php`, `tag.php`, `date.php`, `search.php`, `404.php`, and `attachment.php`.
- Added rich native Customizer options under **Editorial theme settings**: sticky navigation bar, header accent hairline, header date/tagline toggles, container width presets (`1200`/`1320`/`1440 px`), dark canvas tones (`Obsidian`/`Charcoal`/`Midnight`), base body text size (`15`/`16`/`17 px`), display headline weight (`600`/`700`), carousel toggle & slide count, "Explore sections" category strip, latest grid count (`4`/`6`/`8`), sidebar toggle, 3rd category section, card framing styles (`Minimal`/`Framed`/`Elevated`), card excerpt/reading-time/updated-date/share-bar/prev-next/related/author-bio/TOC toggles, footer sections column, X social profile, editable "Read story" label, and a default-on toggleable `titanworks.dev` footer credit (`rel="nofollow noopener noreferrer"`).
- Added sticky header backdrop blur & compact scrolled state, `01 / 04` carousel counter, horizontal sections strip with counts, copy-link share button, inline byline avatar, chip-styled tags, accent-bordered author bio box, card-styled previous/next article navigation, and a 3-column footer with accent top rule.
- Added `screenshot.png` (1200×900), WordPress.org submission headers/metadata in `style.css` and `readme.txt` (including third-party font copyright notices), `$GLOBALS['content_width']`, `wp-block-styles`, `comment-reply`, and automatic RTL stylesheet loading (`build/index-rtl.css`).
- Fixed Customizer category dropdowns to use native `select`, archive heading HTML escaping (`TD-0004`), author avatar rendering (`TD-0003`), search form `<label for>`/`<input id>` association, `aria-labelledby` targets, multibyte reading-time word counting, `unicode-range` typo, in-content link underlines (`link-in-text-block`), and mobile long-word heading wrapping.
- Added complete WordPress Theme Check and core block CSS classes.
- Passed `theme-check` 20260901 with 0 `REQUIRED` errors and Playwright + axe-core (`wcag2a`/`2aa`/`21a`/`21aa`/`22aa`) with 0 violations across verified mobile and desktop routes.

## [0.1.0] - 2026-12-18

- Initial public pre-release (`v0.1.0`) with the approved homepage, category/archive, and single article prototype.

- Added repeatable local fixtures for two publishing authors and one empty author, with bios, local avatar artwork, and generated local passwords.

- Audited fixture state coverage and recorded the missing multi-author fixture state for follow-up.

- Kept the pinned WordPress 6.8 test site on its configured core version by disabling automatic core updates there.
- Fixed local font loading in the block editor so article typography uses the theme's bundled fonts.
- Pinned the official Theme Unit Test data import and added fixture menus/pages plus latest-posts and static-front-page setup.
- Completed the design coverage map for all required template types and states.
- Added the initial homepage, category/archive, and article prototype with a manually controlled lead carousel, Customizer settings, responsive story grids, article navigation, and native comments.
- Added accessible search and navigation interactions, reading progress, back-to-top, article contents links for long posts, and local licensed typography.
