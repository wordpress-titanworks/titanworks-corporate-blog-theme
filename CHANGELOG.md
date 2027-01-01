# Changelog

## Unreleased

## [0.2.5] - 2027-01-01

- Limited the automatic page menu (used when no menu is assigned) to six top-level pages and their subpages, so it can no longer grow into a tall header. Assigned menus are unaffected.
- Fixed static front pages: when Settings → Reading selects a page, that page and its page template are now shown instead of the curated stories homepage.
- Fixed homepage pagination: `/page/2/` and later now list every story instead of repeating the homepage, and *Latest stories* links to the full list.
- Fixed the article contents list exposing headings of password-protected posts, and listing headings from other pages of paginated posts.
- Fixed theme styles leaking into the block editor interface outside the content canvas.
- Fixed the mobile menu and comment form being unreachable when JavaScript is unavailable.
- Fixed horizontal scrolling on phones when an archive has many pages.
- Fixed the header date linking to a 404 in months without posts; it is now plain text and follows the site date format.
- Fixed literal HTML tags in story card titles, missing headings on untitled posts, byline alignment, and mobile sticky header and menu position with the admin bar.

## [0.2.4] - 2026-12-22

- Fixed primary navigation layout when no custom menu is assigned (e.g., WordPress Playground and fresh Theme Unit Test installs):
  - Added `titanworks_primary_menu_fallback()` outputting a bare `<ul class="primary-menu">` without `wp_page_menu()`'s extra `<div>` wrapper.
  - Styled both `.primary-navigation > ul` and `.primary-navigation > div > ul` defensively with `flex-wrap: wrap` and clean list resets.
- Added accessible multi-level dropdown and flyout navigation (`.sub-menu` and `.children`):
  - Progressive-enhancement `.submenu-toggle` buttons with `aria-expanded`, `aria-controls`, screen-reader labels, Escape/focusout/outside-click dismissal, and automatic right-edge alignment flipping.
  - Non-color-only current-page indicator (`aria-current="page"` underline).
  - Scrollable mobile drawer with collapsible nested items and fluid `.site-title` sizing to prevent narrow-viewport overflow on long site names.
- Limited footer navigation `depth` to `1` so nested items stay clean in the footer column.
- Backfilled homepage lead carousel `sticky_or_latest` mode with the latest published posts when fewer sticky posts exist than the configured slide count.

## [0.2.3] - 2026-12-20

- WordPress.org Theme Directory compliance & Theme Unit Test pass:
  - Footer credit link now matches the theme `Theme URI` declared in `style.css`.
  - Homepage lead carousel renders `<h1>` only on slide 1 (`<h2>` on subsequent slides) for strictly one `<h1>` per page.
  - Added `(No title)` fallback helper (`titanworks_get_story_title()`) for untitled posts and guarded empty author links on imported posts with orphaned author IDs.
  - Fixed translator comment formatting in `comments.php` and re-captured an uncropped `1200×900` `screenshot.png`.
- Theme Unit Test layout & WCAG 2.2 AA fixes:
  - Eliminated all desktop (`1440×900`) and mobile (`390×844`) horizontal overflows across `.article-content`, `.article-pagination`, `.comment-list .children`, images, and `<pre>` blocks.
  - Resolved all axe-core violations across 13 Theme Unit Test edge-case templates (`link-in-text-block`, `target-size`, `scrollable-region-focusable`, `link-name`).
- Defaulted lead carousel autoplay to off (toggleable in Customizer) and removed the optional `accessibility-ready` tag while preserving full accessibility compliance.
- Security & packaging hardening: excluded `.env` / `.env.*` files and internal `docs/EDITOR-GUIDE.md` via `.distignore`.
- Verified **0 `REQUIRED` errors** and 0 real warnings in WordPress `theme-check` on the clean unpacked ZIP.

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
