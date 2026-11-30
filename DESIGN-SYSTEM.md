---
name: NAKA Coffee and Space
description: Modern industrial editorial company profile and browse-only menu showcase for an Indonesian coffee shop, anchored by the official NAKA logo, a warm borderless tonal palette, architectural concept space photography, and real NAKA menu product specimens.
colors:
  terracotta: "#BF5501"
  terracotta-cta: "#A85327"
  terracotta-light: "#E88432"
  terracotta-ink: "#8C3B00"
  terracotta-strong: "#A34600"
  terracotta-deep: "#7A3200"
  brand-muted: "#F9E5D2"
  charcoal: "#211F1D"
  charcoal-soft: "#3B302B"
  cream: "#F7F4EF"
  beige: "#EFECE6"
  surface: "#FFFFFF"
  olive: "#7C8655"
  olive-deep: "#6D784A"
  ink: "#292522"
  ink-muted: "#4A433C"
  light-muted: "#CBBFB3"
typography:
  display:
    fontFamily: "Instrument Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 5.2vw, 4.4rem)"
    fontWeight: 600
    fontStretch: "92%"
    lineHeight: 0.96
    letterSpacing: "-0.036em"
  headline:
    fontFamily: "Instrument Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 4.8vw, 4.4rem)"
    fontWeight: 600
    fontStretch: "94%"
    lineHeight: 0.94
    letterSpacing: "-0.032em"
  lead:
    fontFamily: "Instrument Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.45rem, 2.2vw, 1.95rem)"
    fontWeight: 500
    fontStretch: "97%"
    lineHeight: 1.32
    letterSpacing: "-0.018em"
  body:
    fontFamily: "Instrument Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    fontStretch: "100%"
    lineHeight: 1.65
    letterSpacing: "normal"
  label:
    fontFamily: "Instrument Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    fontStretch: "100%"
    lineHeight: 1.4
    letterSpacing: "0.04em"
rounded:
  square: "0"
  control: "4px"
  card: "6px"
  pill: "999px"
  circle: "50%"
spacing:
  xs: "4px"
  sm: "12px"
  md: "24px"
  lg: "48px"
  section: "clamp(80px, 8.5vw, 110px)"
  gutter: "clamp(20px, 4.8vw, 64px)"
components:
  button-hero:
    backgroundColor: "{colors.terracotta-cta}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
    padding: "12px 22px"
    height: "48px"
  button-primary:
    backgroundColor: "{colors.terracotta-ink}"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
    padding: "12px 22px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.terracotta-strong}"
    textColor: "{colors.cream}"
  button-ghost-dark:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    border: "1px solid {colors.charcoal}"
    rounded: "{rounded.control}"
    padding: "12px 22px"
    height: "48px"
  button-ghost-dark-hover:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.cream}"
  space-filter-pill:
    backgroundColor: "transparent"
    textColor: "{colors.light-muted}"
    border: "none"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  space-filter-pill-active:
    backgroundColor: "{colors.terracotta-ink}"
    textColor: "{colors.cream}"
    border: "none"
  menu-preview-card:
    backgroundColor: "{colors.beige}"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.card}"
  menu-category-tab:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.control}"
    padding: "10px 14px"
    minHeight: "48px"
  menu-category-tab-active:
    backgroundColor: "{colors.terracotta-ink}"
    textColor: "{colors.cream}"
    border: "none"
  menu-visual-stage:
    backgroundColor: "{colors.beige}"
    border: "none"
    rounded: "{rounded.card}"
  menu-item-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    border: "none"
  menu-book-spread:
    backgroundColor: "{colors.cream}"
    tableGround: "{colors.charcoal}"
    accentInk: "{colors.terracotta-ink}"
    rounded: "{rounded.square}"
  location-details-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.card}"
  facility-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.card}"
    padding: "20px 22px"
  event-card:
    backgroundColor: "{colors.beige}"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.card}"
  event-category-tag:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.cream}"
    rounded: "{rounded.square}"
    padding: "4px 10px"
  host-format-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    border: "none"
    rounded: "{rounded.card}"
    padding: "20px 22px"
  social-circle:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.terracotta-ink}"
    rounded: "{rounded.circle}"
    border: "1px solid {colors.cream}"
    width: "44px"
    height: "44px"
  social-circle-hover:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.cream}"
    border: "1px solid {colors.charcoal}"
  footer-contact-item:
    backgroundColor: "transparent"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
    border: "none"
    minHeight: "52px"
  menu-toggle:
    backgroundColor: "transparent"
    textColor: "currentColor"
    rounded: "{rounded.control}"
    padding: "10px 14px"
    height: "44px"
  chip-material:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
    padding: "8px 12px"
---

# Design System: NAKA Coffee and Space

## Overview

**Creative North Star: "Warm Borderless Tonal Surfaces & Editorial Menu Showcase"**

Four static pages (`index.html`, `menu.html`, `events.html`, and `about.html`) organize NAKA Coffee and Space around its official supplied emblem, its four real building materials (fired burnt terracotta wall, matte black steel, poured concrete, and olive greenery), its complete 8-category food and beverage menu, and its community events schedule. All four pages share an identical borderless fixed solid Terracotta Ink (`#8C3B00`) navbar (bookending the matching `#8C3B00` footer and transitioning to crisp White `#FFFFFF` on `.is-stuck`) featuring 5 links (`Menu`, `Our Space`, `Events`, `About`, `Visit Us`) plus the EN/ID language dropdown on desktop, switching cleanly to a hamburger `menu-toggle` drawer at `<= 960px`, while the brand logo links back to home.

Home (`index.html`) opens directly below the fixed navbar (`.hero-stage` offset via `padding-top: var(--header-height)`) with a full-bleed architectural entrance photograph (`hero-atmosphere.jpg` at `clamp(540px, 92svh, 880px)`), carrying an integrated bottom-left editorial text block (`max-width: 540px`) over a transparent directional dark scrim (`90deg` left-to-right on desktop, `to top` at `<= 768px`, zero solid card behind text) with a solid terracotta `#A85327` `Explore Menu` CTA and plain `Get Directions ->` link. Home then flows through a Charcoal (`#211F1D`) Our Space mosaic with borderless pill filters (`All` / `Indoor` / `Outdoor`), a Cream (`#F7F4EF`) **Menu Showcase Teaser (`#menu-preview`)** with borderless Warm Stone (`#EFECE6`) category cards, real 32-bit RGBA product specimens, divider-free flex name-and-price rows, and arrow `.text-link--arrow` links, into a unified Warm Stone (`#EFECE6`) **Visit Us & Outlet Facilities (`#location`)** band combining verified Ciracas address, daily opening hours (`09:00 - 23:00`), live Google Maps embed, and 5 borderless `#FFFFFF` Outlet Facilities cards without address duplication.

Events (`events.html`) follows the tonal rhythm Terracotta Ink (`#8C3B00`) Header -> Cream (`#F7F4EF`) Compact Hero & Upcoming Events (borderless Warm Stone `#EFECE6` cards) -> Charcoal (`#211F1D`) Past Events Gallery -> Warm Stone (`#EFECE6`) Host Your Event (borderless `#FFFFFF` format cards) -> Terracotta Ink (`#8C3B00`) Footer, rendering cards from a single `NAKA_EVENTS` array in `assets/js/main.js` with automatic past-date archiving, `Intl.DateTimeFormat` localization, rectilinear `0px` category tags, native `<dialog>` lightbox support, and WhatsApp-only inquiries.

Menu (`menu.html`) is strictly a **browse-only editorial showcase (etalase)** with zero cart or online ordering, following the tonal rhythm Terracotta Ink (`#8C3B00`) Header -> Cream (`#F7F4EF`) Split Studio Showcase -> Charcoal (`#211F1D`) Animated Menu Book -> Terracotta Ink (`#8C3B00`) Footer. Part 1 (`.menu-studio`) pairs a `292px` sticky Left Category Rail (`.menu-rail`: 8 borderless custom-SVG category selector tabs with NO `All` button, defaulting to `Coffee` and supporting `?category=` deep links, right-aligned tabular counts, and tonal `#EFECE6` `#menu-book` jump link) with a Right Interactive Stage & Ledger (`.menu-stage-col`: full-width borderless Warm Stone `#EFECE6` `.menu-visual-stage` with active 32-bit RGBA specimens directly above a divider-free 2-column `.menu-items-grid` list covering all **68 main items + 4 Coffee Add-Ons** across 8 categories). Part 2 (`#menu-book`) presents a full animated 10-page Heyzine-style NAKA Editorial Menu Book on Charcoal (`#211F1D`) with Cream (`#F7F4EF`) paper, binding crease, layered paper-edge stacks, all 9 extracted RGBA product specimens, 6 desktop book states (`> 900px`) / single-page flip mode (`<= 900px`), drag-to-flip and click-to-flip 3D `rotateY` interaction, range scrubber, chapter quick-jump buttons, keyboard arrows, and `#page/1`..`#page/10` hash navigation.

All four pages close with a shared borderless flat solid Terracotta Ink (`#8C3B00`) footer organized as a 2-column layout (`.footer-grid`: `Brand & Follow Us` and `Contact`) above `.footer-bottom`, separated cleanly by whitespace rather than horizontal divider lines.

One variable typeface carries the whole identity: **Instrument Sans** (single self-hosted variable `.woff2` family with `wght` 400-700 and `wdth` 75%-100%, matching NAKA's official Instagram brand voice). Hierarchy relies on generous whitespace (`80px-110px` section padding), typography weight/color contrast, and warm tonal surface elevation (`#F7F4EF` / `#EFECE6` / `#FFFFFF`) with zero decorative shadows.

**Key Characteristics:**

- Official NAKA Coffee & Space SVG logo system with adaptive color rules across `#8C3B00`, `#FFFFFF`, and `#211F1D` grounds
- 4-page static architecture (`index.html`, `menu.html`, `events.html`, `about.html`) connected by a 5-link fixed navbar (`Menu`, `Our Space`, `Events`, `About`, `Visit Us`) plus EN/ID language dropdown, mobile hamburger drawer (`<= 960px`), and shared borderless 2-column Terracotta Ink footer
- Full-bleed Home Hero (`hero-atmosphere.jpg`, `clamp(540px, 92svh, 880px)`) with directional dark gradient scrim (`90deg` desktop / `to top` mobile `<= 768px`) and bottom-left editorial overlay (`#A85327` `Explore Menu` + `Get Directions ->`)
- Borderless warm tonal card system (`#F7F4EF` page ground, `#EFECE6` Warm Stone cards/bands, `#FFFFFF` elevated cards on Warm Stone) with zero horizontal divider lines across lists, cards, facilities, and footer
- Borderless pill filter tabs (`border-radius: 999px`) for Our Space (`All` / `Indoor` / `Outdoor`) and simple arrow text-links (`->`) under Home Menu Showcase cards
- Unified Visit Us & Outlet Facilities (`#location`) on Warm Stone `#EFECE6` combining verified Ciracas address, daily opening hours (`09:00 - 23:00`), live Google Maps embed, and 5 borderless `#FFFFFF` facility tiles
- Two-part browse-only Menu Showcase (`menu.html`) covering all **68 main items + 4 Coffee Add-Ons** across 8 categories + animated 10-page Heyzine-style Menu Book
- Data-driven Events page (`events.html`) with automatic past-event rollover, `Intl.DateTimeFormat` localization, WhatsApp-only actions, and native `<dialog>` lightbox
- Single self-hosted variable `Instrument Sans` typography with `tabular-nums`, bilingual EN/ID copy via `assets/js/i18n.js`, zero decorative shadows, and zero em dashes (U+2014)

## Brand Mark & Logo System

The official NAKA Coffee & Space logo consists of an organic cursive `n` emblem topped with a small spiral and dot, paired with uppercase `NAKA COFFEE & SPACE`.

### Assets
- `assets/images/naka-mark.svg`: Standalone organic `n` emblem.
- `assets/images/naka-logo-vertical.svg`: Official stacked vertical lockup (`n` emblem above `NAKA COFFEE & SPACE`).
- `assets/images/favicon.svg`: Browser favicon (`n` emblem centered on a Cream square).
- Inline SVG lockups embedded directly in `index.html`, `menu.html`, `events.html`, and `about.html` for crisp adaptive styling without extra HTTP requests.

### Placement & Lockups
- **Navbar & Mobile Menu:** Horizontal lockup (`n` emblem + `NAKA COFFEE & SPACE` wordmark).
- **Shared Footer:** Stacked vertical emblem lockup matching official logo proportions.
- **Browser Favicon:** `n` emblem on Cream square (`favicon.svg`).

### Adaptive Logo Color Rules
- **Unscrolled Terracotta Ink Header (`#8C3B00`):** Clean monochrome Cream `#F7F4EF` (`6.99:1` AA+) for both the horizontal `n` emblem and `NAKA COFFEE & SPACE` wordmark on borderless solid `#8C3B00`, bookending the matching `#8C3B00` footer.
- **Scrolled White Header (`.is-stuck`, `#FFFFFF`):** Official burnt terracotta `#BF5501` emblem paired with deep terracotta ink `#8C3B00` wordmark and `#292522` dark ink links.
- **Dark Charcoal Ground (Mobile Menu, `#211F1D`):** Warm terracotta light `#E88432` emblem (`6.08:1`) paired with Cream `#F7F4EF` wordmark (`14.99:1`).
- **Flat Terracotta Ink Footer (`#8C3B00`):** Crisp monochrome Cream `#F7F4EF` (`6.99:1` AA+) for both the stacked `n` emblem and `NAKA COFFEE & SPACE` wordmark.

## Colors

A warm industrial palette calibrated directly from the official NAKA logo and the building's real materials: burnt fired clay, black steel, warm limewash cream, poured concrete stone, and tropical foliage. All text pairings are mathematically verified for WCAG 2.2 AA contrast.

### Primary (Calibrated Terracotta)

- **Fired Terracotta** (`--color-brand`, `#BF5501`): exact pixel match sampled from the official NAKA logo. Used for the terracotta material swatch, brand emblem on light grounds, and scrolled active nav underline (`4.18:1` on `#F7F4EF`; graphic use only, never small body text on cream).
- **Hero Terracotta CTA** (`--color-terracotta-cta`, `#A85327`): warm terracotta primary button fill on the Home Hero (`Explore Menu`, `#FFFFFF` text at `5.37:1` AA).
- **Terracotta Ink** (`--color-brand-ink`, `#8C3B00`): readable deep terracotta (`6.99:1` on cream `#F7F4EF`, `6.45:1` on warm stone `#EFECE6`). Used as the unscrolled `.site-header` ground, flat solid `.site-footer` ground, primary button fills, active menu category selector tab fills, active Our Space filter pill fill, Animated Menu Book ink accents, scrolled White header wordmark, tabular menu prices, readable terracotta `.text-link` links, and `.social-circle` default glyph color (`6.99:1`).
- **Terracotta Strong** (`--color-brand-strong`, `#A34600`): primary button hover fill (`5.59:1` with `#F7F4EF` text, AA).
- **Terracotta Deep** (`--color-brand-deep`, `#7A3200`): deep terracotta accent (`8.39:1` with `#F7F4EF` text, AAA).
- **Terracotta Light** (`--color-brand-light`, `#E88432`): warm luminous terracotta for dark Charcoal `#211F1D` grounds (`6.08:1` AA): dark-ground mobile menu emblem, active mobile menu item, and Our Space accents.
- **Warm Cream Muted** (`--color-brand-muted`, `#F9E5D2`): secondary text, labels, inactive nav links, arrows, and prototype notes on the flat solid Terracotta Ink (`#8C3B00`) footer (`6.14:1` AA).

### Secondary

- **Olive Greenery** (`#7C8655`) / **Olive Deep** (`#6D784A`): restrained natural accent used strictly once on the About Material Character 4-swatch board (`.section--materials`). Never used as a text color; labels sit on high-contrast dark chips over it.

### Neutral (Warm Tonal Grounds)

- **Charcoal** (`#211F1D`): Our Space dark band, Animated Menu Book (`#menu-book`) studio table band and binding crease, Past Events dark band, mobile menu ground, dark-outline ghost button border/hover fill, and `.social-circle` hover fill (`14.99:1` with Cream `#F7F4EF`).
- **Charcoal Soft** (`#3B302B`): light stop of the dark charcoal gradient (`linear-gradient(135deg, #211F1D 0%, #3B302B 100%)`).
- **Cream** (`#F7F4EF`): primary light page ground (Home `#menu-preview`, Menu Split Studio Showcase `.menu-studio`, Animated Menu Book paper sheets, Events hero & Upcoming Events, About `.about-intro` and Material Character), monochrome logo and primary text/values/icons on the flat Terracotta Ink footer, and `.social-circle` default circle fill and hover glyph color.
- **Warm Stone** (`#EFECE6`): secondary tonal surface for Home unified Visit Us (`#location`), borderless `#menu-preview` cards, Menu visual stage (`.menu-visual-stage`) & Coffee subgroups/Add-Ons, Events cards & Host Your Event band, and `Designed to linger` story band (`about.html`).
- **White Surface** (`#FFFFFF`): borderless elevated card surface on Warm Stone `#EFECE6` grounds (Home `.location-details`, `.facility-card`, `.map-panel__frame`, Events `.host-format`), plus scrolled `.site-header.is-stuck`.
- **Ink** (`#292522`): primary body text and menu item titles on cream (`13.86:1`) and warm stone (`12.80:1`).
- **Ink Muted** (`#4A433C`): secondary text, menu descriptions, and metadata on cream (`8.87:1`) and warm stone (`8.19:1`).
- **Light Muted** (`#CBBFB3`): secondary text and inactive Our Space filter pills on charcoal (`9.11:1`).

## Typography

**Brand Font:** `Instrument Sans` (with `Helvetica Neue, Arial, sans-serif`)

Single self-hosted variable `.woff2` family (`wght` 400-700, `wdth` 75%-100%) with `font-display: swap`, matching NAKA's official Instagram brand voice (such as "Meet Naka." and "Hai, aku Naka.").

- **Display & Section Headlines:** `Instrument Sans`, weight `600`, slightly condensed variable width (`font-stretch: 92%-94%`), tight tracking (`-0.032em` to `-0.038em`), crisp architectural sans.
- **Lead:** `Instrument Sans`, weight `500`, `font-stretch: 97%`.
- **Body, Navigation, Labels, Wordmarks & Tabular Numerals:** `Instrument Sans`, `font-stretch: 100%`, weight `400-600`. Use `font-variant-numeric: tabular-nums` on all menu prices (`K`), opening hours, event dates/times, and WhatsApp phone numbers so columns align cleanly. All functional labels stay at or above the `0.75rem` (`12px`) legibility floor across breakpoints.

## Layout

Centered content container capped at `1240px` with fluid gutters (`clamp(20px, 4.8vw, 64px)`) and generous section vertical padding (`--section-space: clamp(80px, 8.5vw, 110px)` desktop, `56px` mobile). Four static pages share an identical fixed 5-link header (switching to mobile hamburger drawer at `<= 960px`) and borderless flat Terracotta Ink footer:

- **`index.html` (Home):** Full-bleed Architectural Hero (`#top`, `clamp(540px, 92svh, 880px)` with directional dark scrim and bottom-left editorial overlay) -> Charcoal Our Space mosaic (`#our-space`, 12-column grid with borderless pill `All` / `Indoor` / `Outdoor` filter tabs and `<dialog>` lightbox) -> Cream `#F7F4EF` Menu Showcase Teaser (`#menu-preview`, 3 borderless `#EFECE6` cards with real 32-bit RGBA product specimens, divider-free flex price rows, arrow text-links, and `Explore Full Menu` CTA) -> Warm Stone `#EFECE6` Unified Visit Us & Outlet Facilities (`#location`, borderless `#FFFFFF` details card + borderless live Google Maps embed + 5 borderless `#FFFFFF` facility cards) -> Borderless flat solid Terracotta Ink (`#8C3B00`) 2-column Footer.
- **`menu.html` (Menu Showcase / Etalase):** Terracotta Ink (`#8C3B00`) Header -> Part 1: Cream (`#F7F4EF`) Split Studio Showcase (`.menu-studio`, sticky `.menu-rail` with 8 borderless SVG category tabs + borderless Warm Stone `#EFECE6` `.menu-visual-stage` + divider-free 2-column `.menu-items-grid` covering all **68 main items + 4 Coffee Add-Ons**) -> Part 2: Charcoal (`#211F1D`) Full Animated NAKA Editorial Menu Book (`#menu-book`, 10-page Heyzine-style 3D flipbook) -> Borderless Terracotta Ink Footer.
- **`events.html` (Events):** Terracotta Ink (`#8C3B00`) Header -> Cream (`#F7F4EF`) Compact Hero (`.events-hero`) & 2-column Upcoming Events grid (`#upcoming-events`, borderless `#EFECE6` cards + automatic empty state) -> Charcoal (`#211F1D`) Past Events gallery (`#past-events`, native `<dialog>` lightbox) -> Warm Stone (`#EFECE6`) Host Your Event split (`#host-event`, WhatsApp CTA + 3 borderless `#FFFFFF` format cards) -> Borderless Terracotta Ink Footer.
- **`about.html` (About):** Full-bleed courtyard hero (`space-terracotta-courtyard.jpg` at `calc(100svh - var(--header-height))` above divider-free Cream `.about-intro`) -> Cream `Material Character` 4-swatch board (`.section--materials`) -> Warm Stone `#EFECE6` single-photo `Designed to linger` split (`.section--courtyard-story`) -> Borderless Terracotta Ink Footer.

Responsive breakpoints: `960px` (inline nav hides and hamburger `menu-toggle` activates; split grids stack; `.menu-rail` adapts into a `4x2` tonal icon grid; material board shifts to 2 columns; footer stays 2 columns), `900px` (Animated Menu Book `#menu-book` switches from 6 desktop book states to single-page flip mode `Page 01 / 10` to `Page 10 / 10`), `768px` (Home Hero directional scrim switches from `90deg` to `to top`), `760px` (Outlet Facilities grid, Upcoming Events, Past Events, and Coffee menu subgroups collapse to 1 column), `620px` (single-column space mosaic, stacked CTAs, `2x4` mobile menu category tabs with `>= 48px` tap targets, single-column menu list, single-column footer stack), and `380px` (compact header spacing, zero horizontal overflow down to `320px`).

## Elevation & Depth

Flat and borderless by default. Visual hierarchy comes from generous whitespace (`80px-110px` vertical section spacing) and clean warm tonal surface steps (`#F7F4EF` Cream page ground -> `#EFECE6` Warm Stone secondary ground/cards -> `#FFFFFF` White elevated cards on Warm Stone, alongside `#211F1D` Charcoal and `#8C3B00` Terracotta Ink bands) with zero horizontal divider lines across lists, cards, facilities, and footer. Functional borders remain only where an interactive frame explicitly requires definition (`.button--ghost-dark`, `.lang-dropdown__menu`, `<dialog>` sheets, `.menu-toggle`). The only `box-shadow` in the stylesheet is the functional dual-ring `:focus-visible` indicator (`outline: 2px solid #F7F4EF` + `box-shadow: 0 0 0 5px #211F1D`) and the skip-target top bar on `main:focus`.

## Shapes

- **Interactive controls (`--radius: 4px`):** primary/hero/ghost buttons, language dropdown trigger, menu category selector tabs, footer contact row hover areas, material chips, and Menu Book controls.
- **Borderless tonal cards & media frames (`--radius-card: 6px`):** `.menu-preview-pillar`, `.menu-visual-stage`, `.menu-subgroup`, `.menu-addons-bar`, `.location-details`, `.facility-card`, `.map-panel__frame`, `.space-shot`, `.event-card`, `.events-empty`, `.host-format`, `.material`, and `.courtyard-split__media img`.
- **Rectilinear (`0px`):** `.event-card__category` labels, Animated Menu Book paper sheets, and `<dialog>` frames.
- **Pill (`999px`):** reserved strictly for borderless Our Space gallery filter tabs (`.space-filter`).
- **Circle (`50%`):** reserved strictly for `44px x 44px` `.social-circle` footer icon buttons.
- **Borderless product specimens:** all 9 real 32-bit RGBA menu product PNGs render directly on warm surfaces with zero inner frames or captions underneath. No decorative drop shadows or glows anywhere.

## Components

### Navigation
- **Desktop (`> 960px`):** Borderless fixed navbar (`.site-header`) with horizontal NAKA logo lockup (linking to home), **5 inline links** (`Menu`, `Our Space`, `Events`, `About`, `Visit Us` / ID: `Menu`, `Ruang Kami`, `Acara`, `Tentang`, `Kunjungi Kami`), and the EN/ID `.lang-dropdown` menu. Starts solid Terracotta Ink (`#8C3B00`) with monochrome Cream (`#F7F4EF`) ink; transitions past `20px` scroll (`.is-stuck`) to crisp White (`#FFFFFF`) with `#BF5501` emblem, `#8C3B00` wordmark, and `#292522` links.
- **Mobile (`<= 960px`):** `.primary-nav` hides and the `44px` hamburger `menu-toggle` activates, opening a full-screen Charcoal drawer with divider-free display links, EN/ID `.lang-switch`, focus trapping, `inert` background, Escape close, and focus restoration.
- **No-JS:** Header stays static and inline nav wraps cleanly at `<= 960px`.

### Home Architectural Hero (`index.html`, `#top`)
- `.hero-stage` starts below the fixed navbar (`padding-top: var(--header-height)`). `.hero-photo` frames `hero-atmosphere.jpg` full-bleed (`height: clamp(540px, 92svh, 880px)`).
- `.hero-photo__scrim` overlays a transparent directional dark gradient (`90deg` left-to-right on desktop, `to top` at `<= 768px`) without any solid card behind text.
- `.hero-overlay` / `.hero-content` (`max-width: 540px`) anchors bottom-left with meta (`Ciracas, East Jakarta · Open Daily 09:00 - 23:00`), H1 (`NAKA Coffee & Space`), 2-3 line description, solid terracotta `#A85327` `Explore Menu` CTA (`.button--hero`), and plain `Get Directions ->` link (`.hero-link`) smooth-scrolling to `#location`.

### Our Space Mosaic, Pill Filters & Lightbox (`index.html`)
- Asymmetric 12-column photographic showcase of 5 borderless architectural concept visuals (`Coffee Bar`, `Indoor Seating`, `Terracotta Courtyard`, `Communal Pavilion`, `Garden Corner`).
- Borderless pill `All` / `Indoor` / `Outdoor` filter tabs (`.space-filter`, `border-radius: 999px`, `>= 44px` tap targets; active solid `#8C3B00` with `#F7F4EF` text, inactive plain `#CBBFB3` text).
- Clicking any tile opens a native `<dialog>` lightbox displaying the full image, title, zone and positional counter (`zone · n / total`), Previous/Next buttons, arrow-key navigation, and Escape/backdrop close.

### Menu Showcase Teaser (`index.html`, `#menu-preview`)
- Cream (`#F7F4EF`) band housing 3 borderless Warm Stone (`#EFECE6`) `.menu-preview-pillar` cards with real 32-bit RGBA product specimens (zero captions underneath), divider-free `flex` name-and-price rows contrasting `#292522` item names against `#8C3B00` tabular prices, simple arrow text-links (`.text-link--arrow` with `->`), and a primary `Explore Full Menu` CTA linking to `menu.html`.

### Browse-Only Menu Showcase (`menu.html`)
- **Part 1 (`.menu-studio`, Cream `#F7F4EF`):** Sticky `292px` Left Category Rail (8 borderless custom `1.5px` SVG category tabs, NO `All` button, defaulting to `Coffee`, supporting `?category=` deep links, plus tonal `#EFECE6` `#menu-book` jump link) beside borderless Warm Stone `#EFECE6` `.menu-visual-stage` and divider-free 2-column `.menu-items-grid` covering all **68 main items + 4 Coffee Add-Ons**, with Warm Stone `#EFECE6` Coffee subgroups and Add-Ons tray.
- **Part 2 (`#menu-book`, Charcoal `#211F1D`):** Interactive 10-page Heyzine-style flipbook on Cream `#F7F4EF` paper with all 9 extracted RGBA product specimens, 6 desktop book states (`> 900px`) / single-page mode (`<= 900px`), layered paper-edge stacks, drag-to-flip and click-to-flip 3D `rotateY` interaction, range scrubber, chapter quick-jump buttons, keyboard arrows, `#page/1`..`#page/10` hash navigation, and `Open Original Heyzine Flipbook` link.

### Unified Visit Us & Outlet Facilities (`index.html`, `#location`)
- Warm Stone (`#EFECE6`) band consolidating location, hours, map, and facilities with zero duplication:
  - **Top split (`.location-layout`):** `Visit Us` / `Kunjungi Kami` intro, borderless `#FFFFFF` `.location-details` card (`Area`, confirmed Ciracas `Address`, daily `Opening Hours` `09:00 - 23:00` in tabular numerals), `Get Directions` Google Maps CTA + `Ask on WhatsApp ->` arrow text-link, beside the borderless `#FFFFFF`-framed live Google Maps iframe embed.
  - **Bottom split (`.location-facilities`):** `Outlet Facilities` heading & subtitle beside a 2-column grid (1 column at `<= 760px`) of 5 borderless `#FFFFFF` `.facility-card` tiles (`Indoor AC & Open-Air Courtyard`, `Free Wi-Fi & Power Outlets`, `Smoking & Non-Smoking Areas`, `Prayer Room (Mushola)`, `Parking Area`).

### Material Character & Courtyard Story (`about.html`)
- **Courtyard Hero (`.about-stage`):** Full-bleed `space-terracotta-courtyard.jpg` above divider-free Cream `.about-intro` with understated `.text-link` links.
- **Material Character Board (`.section--materials` on Cream `#F7F4EF`):** 4-swatch borderless `.material-band` (`Terracotta`, `Black Steel`, `Concrete`, `Greenery`) with high-contrast `.material__tag` chips.
- **Designed to Linger (`.section--courtyard-story` on Warm Stone `#EFECE6`):** Borderless `space-communal-table.jpg` split beside concise story copy and actions.

### Events Showcase (`events.html`)
- **Compact Cream Hero (`.events-hero`):** Divider-free intro on Cream `#F7F4EF` with prototype schedule disclosure note.
- **Upcoming Events (`#upcoming-events` on Cream `#F7F4EF`):** 2-column grid of borderless Warm Stone `#EFECE6` `.event-card` tiles rendered from `NAKA_EVENTS`, sorted ascending by nearest date, with rectilinear `0px` category tags, `Intl.DateTimeFormat` dates in `tabular-nums`, WhatsApp Bulk & Event Order CTA, and automatic borderless `.events-empty` state with `data-placeholder="instagram"`.
- **Past Events (`#past-events` on Charcoal `#211F1D`):** Automatically receives past-dated events in a 2-column gallery wired to the shared native `<dialog>` lightbox.
- **Host Your Event (`#host-event` on Warm Stone `#EFECE6`):** Space-rental WhatsApp CTA paired with 3 borderless `#FFFFFF` `.host-format` cards (birthdays, team meetings, community gatherings). Zero forms, booking widgets, or payments.

### Borderless Flat Solid Terracotta Ink Footer (`.site-footer`)
- Shared across all 4 pages on flat solid Terracotta Ink (`#8C3B00`) with zero horizontal divider lines, organized in 2 balanced columns (`.footer-grid`: `Brand & Follow Us` and `Contact`) above `.footer-bottom` separated by generous vertical spacing.
- **Column 1 (`Brand & Follow Us`):** Stacked vertical NAKA logo in monochrome Cream (`#F7F4EF`), Warm Cream Muted (`#F9E5D2`) description, and `44px x 44px` circular Instagram and TikTok `.social-circle` buttons opening the pending-link `<dialog>`.
- **Column 2 (`Contact`, `#contact`):** Divider-free WhatsApp (`Customer Service` `+62 812 0000 0001`, `Bulk & Event Order` `+62 812 0000 0002`) and Google Maps Location rows with subtle translucent hover highlight, plus Warm Cream Muted prototype disclosure note.
- **Bottom Legal Bar (`.footer-bottom`):** Copyright line and pre-launch prototype disclosure in Warm Cream Muted (`#F9E5D2`).

### Placeholder Dialog
- Native `<dialog>` used strictly for pending social profile links (`Instagram`, `TikTok`), closing via Close button, Escape, or backdrop click and returning focus to the triggering control.

## Do's and Don'ts

### Do:
- **Do** use the official supplied NAKA SVG lockups and follow the adaptive color rules for `#8C3B00`, `#FFFFFF`, and `#211F1D` grounds across all four pages.
- **Do** preserve the Home Hero directional dark scrim (`90deg` desktop / `to top` `<= 768px`) so text stays legible at WCAG AA without placing a solid card behind hero copy or obscuring the coffee bar and courtyard on the right.
- **Do** separate sections, cards, menu rows, facilities, and footer columns with generous whitespace (`80px-110px` section padding) and warm tonal surface contrast (`#F7F4EF` / `#EFECE6` / `#FFFFFF`) rather than horizontal divider lines or heavy box outlines.
- **Do** keep `menu.html` strictly browse-only in its two-part architecture covering all **68 main items + 4 Coffee Add-Ons** across 8 categories with borderless 32-bit RGBA product specimens sitting directly on warm surfaces.
- **Do** keep Home's location, opening hours, live Google Maps embed, and 5 Outlet Facilities consolidated inside `#location` without duplicating address information.
- **Do** activate the mobile hamburger `menu-toggle` drawer cleanly at `<= 960px` so the header stays single-row across mobile and tablet viewports.
- **Do** keep all functional labels at or above `0.75rem` (`12px`) and interactive targets at least `44px`.
- **Do** maintain full bilingual EN/ID parity in `assets/js/i18n.js` (including `aria-label` attributes and `Intl.DateTimeFormat` event dates) and verify every color pairing mathematically for WCAG AA contrast.

### Don't:
- **Don't** place a solid background card behind the Home Hero text or re-introduce rigid horizontal divider lines (`border-top`, `border-bottom`, `<hr>`) across cards, menu rows, facilities, or footer columns.
- **Don't** duplicate address or opening hours in a separate section outside `#location` on Home.
- **Don't** add shopping carts, online ordering, checkout buttons, forms, or delivery widgets to `menu.html`, `events.html`, or `#menu-preview`.
- **Don't** place outer box borders, inset hairline frames, or captions underneath menu product specimen images, use emoji for menu category icons, add an `All` button to `.menu-rail`, or add visible Previous/Next buttons to `#menu-book`.
- **Don't** set small body text in base `#BF5501` on Cream `#F7F4EF` (`4.18:1` fails AA for normal text).
- **Don't** invent business history, awards, testimonials, or unconfirmed menu items/prices outside NAKA's official Heyzine flipbook.
- **Don't** add decorative drop shadows, glows, or em dashes (U+2014) in UI copy or documentation.
