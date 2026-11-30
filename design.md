# NAKA Coffee and Space: Design Specification

> **Document:** `design.md`
> **Project:** NAKA Coffee and Space Company Profile & Menu Showcase
> **Version:** 2.2
> **Design direction:** Modern Industrial Coffee Brand (Warm Borderless Tonal System & Editorial Showcase)
> **Primary format:** Responsive 4-page static website (`index.html`, `menu.html`, `events.html`, `about.html`)

---

## 1. Project Overview

**NAKA Coffee and Space** is an Indonesian coffee shop located in Ciracas, East Jakarta. This 4-page static website serves as NAKA's digital brand presence, architectural space showcase, browse-only menu showcase (etalase), and community events page.

The site introduces NAKA's physical environment and official brand identity, presents the complete food and beverage menu with real product specimen photography from NAKA's official menu book, shares upcoming and past community gatherings along with private space inquiries via WhatsApp, provides verified location, facilities, and operating hours in one unified Visit Us section without duplication, and connects visitors directly to NAKA's WhatsApp channels and social profiles in both English and Indonesian (`EN` / `ID`).

### Primary objectives

- Lead with NAKA's real material character: burnt terracotta walls, matte black steel structure, poured concrete, and open-air tropical greenery.
- Open Home cleanly with the full-bleed architectural entrance photograph (`hero-atmosphere.jpg`) paired with an integrated bottom-left text overlay over a directional dark scrim so the coffee bar and courtyard remain unobstructed on the right.
- Keep layouts airy and uncluttered by replacing rigid divider lines and heavy box outlines with generous whitespace (`80px-110px` section padding) and warm tonal surface shifts (`#F7F4EF`, `#EFECE6`, `#FFFFFF`).
- Showcase indoor and outdoor seating areas through a clean, visual-first architectural gallery inside **Our Space** with borderless pill filter tabs.
- Present NAKA's complete **Menu Showcase** (`menu.html`) through a zero-scroll 2-column Split Studio Showcase with custom architectural SVG category icons, real 32-bit RGBA product specimens, divider-free flex-aligned tabular pricing in thousands IDR (`K`), and a full animated 10-page editorial Menu Book adapted from NAKA's official Heyzine flipbook.
- Publish upcoming events, past event archives, and private event space inquiries on **Events** (`events.html`) driven by a single data array with automatic past-event rollover and WhatsApp-only actions.
- Consolidate location, daily operating hours (`09:00 - 23:00`), Google Maps directions, and single-outlet Ciracas facilities into a single unified **Visit Us (`#location`)** section on Home.
- Provide direct one-tap WhatsApp contact lines (`Customer Service` and `Bulk & Event Order`) and clear access to social channels.
- Stay honest about pre-launch prototype items (concept space visuals, sample event schedule and posters, dummy WhatsApp numbers, pending social links, and pending business story) while presenting all confirmed business facts accurately.

### Out of scope

This website is a static company profile and browse-only menu showcase, not a transactional web application. It intentionally excludes:

- Shopping cart, online ordering, or checkout flows.
- Payment processing or delivery integration.
- Table reservation management.
- User registration, login, or accounts.
- Admin dashboard, CMS, database, or backend services.

---

## 2. Brand Identity

### 2.1 Visual direction

**Modern Industrial Coffee Brand (Warm Borderless Tonal System)**

The visual language translates NAKA's actual physical space and official logo into a warm, breathable, architectural web system:

- Fired burnt terracotta exterior and feature walls (`#BF5501` / `#A85327` / `#8C3B00`).
- Matte black structural steel framing and canopy (`#211F1D`).
- Warm poured concrete and limestone surfaces (`#F7F4EF` Cream / `#EFECE6` Warm Stone / `#FFFFFF` Card Surface).
- Tropical courtyard trees and greenery (`#7C8655`).
- Generous vertical whitespace (`80px-110px` between sections) and borderless warm tonal cards instead of horizontal divider rules or boxed outlines.

### 2.2 Color palette (Calibrated System)

Every color is calibrated directly to the official NAKA logo and verified mathematically for WCAG 2.2 AA contrast.

| Token | Hex / Value | Role and Contrast Guidance |
| :--- | :--- | :--- |
| `--color-brand` | `#BF5501` | Exact official NAKA logo terracotta. Emblem on white/cream, active underline on scrolled header, and terracotta material swatch (`4.18:1` on `#F7F4EF`; graphic use only, never small body text on cream). |
| `--color-terracotta-cta` | `#A85327` | Calibrated warm terracotta primary CTA inside the Home Hero (`Explore Menu`, `#FFFFFF` text at `5.37:1` AA) and hover accent. |
| `--color-brand-ink` | `#8C3B00` | Readable deep terracotta (`6.99:1` on cream `#F7F4EF`, `6.45:1` on warm stone `#EFECE6`). Unscrolled navbar ground, flat solid footer ground, primary button fill, scrolled navbar wordmark, active category selector tab, active Our Space filter pill, tabular menu prices, arrow text-links, Menu Book ink accents, and `.social-circle` default glyph. |
| `--color-brand-strong` | `#A34600` | Primary button hover fill (`5.59:1` with `#F7F4EF` text, AA). |
| `--color-brand-deep` | `#7A3200` | Deep terracotta stop (`8.39:1` with `#F7F4EF` text, AAA). |
| `--color-brand-light` | `#E88432` | Warm luminous terracotta for Charcoal `#211F1D` dark grounds (`6.08:1` AA): mobile menu emblem, active mobile nav item, and dark-ground Our Space accents. |
| `--color-brand-muted` | `#F9E5D2` | Warm cream muted text for secondary copy, labels, inactive nav links, and prototype notes on `#8C3B00` footer surfaces (`6.14:1` AA). |
| `--color-charcoal` | `#211F1D` | Our Space section ground, Animated Menu Book studio table band (`#menu-book`) and binding crease, Past Events ground, mobile menu drawer ground, dark-outline ghost button border/hover fill, and `.social-circle` hover fill (`14.99:1` with `#F7F4EF`). |
| `--color-charcoal-soft` | `#3B302B` | Secondary dark stop for subtle dark surface gradients. |
| `--color-cream` | `#F7F4EF` | Primary light page ground (Home `#menu-preview`, Menu Split Studio Showcase `.menu-studio`, Animated Menu Book paper sheets, Events hero & Upcoming Events, About `.about-intro` and Material Character), monochrome footer logo/primary text, and `.social-circle` default fill/hover glyph. |
| `--color-beige` | `#EFECE6` | Secondary Warm Stone tonal surface for Home unified Visit Us (`#location`), borderless `#menu-preview` cards, Menu `.menu-visual-stage` & Coffee subgroups/Add-Ons, Events cards & Host Your Event band, and About `Designed to linger` (`.section--courtyard-story`). |
| `--color-surface` | `#FFFFFF` | Borderless elevated warm card surface sitting cleanly on Warm Stone (`#EFECE6`) grounds: Home `#location` details card, 5 Outlet Facilities cards, live map frame container, Events Host format cards, and scrolled `.site-header.is-stuck`. |
| `--color-text-dark` | `#292522` | Primary dark ink on cream (`13.86:1`) and warm stone (`12.80:1`); scrolled White header links. |
| `--color-text-muted-dark` | `#4A433C` | Secondary body copy, menu item descriptions, and metadata on cream (`8.87:1`) and warm stone (`8.19:1`). |
| `--color-text-muted-light` | `#CBBFB3` | Secondary text and captions on charcoal (`9.11:1`). |
| `--color-olive` | `#7C8655` | Restrained natural greenery accent used strictly once on the About Material Character 4-swatch board (with `--color-olive-deep: #6D784A`). Never used as body text. |

### 2.3 Gradients, surfaces, and geometry

- **Borderless warm tonal planes:** Pages flow cleanly across alternating tonal bands (`Dark Hero -> Charcoal -> Cream #F7F4EF -> Warm Stone #EFECE6 -> Terracotta Ink #8C3B00 Footer`) separated by generous whitespace (`--section-space: clamp(80px, 8.5vw, 110px)` on desktop, `56px` on mobile) instead of horizontal divider rules (`border-top`, `border-bottom`, `<hr>`). Cards on Cream `#F7F4EF` use borderless Warm Stone `#EFECE6`; cards on Warm Stone `#EFECE6` use borderless White `#FFFFFF`.
- **Calibrated gradients:**
  - **Home Hero directional dark scrim (`.hero-photo__scrim`):** `linear-gradient(90deg, rgba(22, 19, 17, 0.82) 0%, rgba(22, 19, 17, 0.45) 50%, rgba(22, 19, 17, 0.05) 100%)` on desktop (`> 768px`), switching to `linear-gradient(to top, rgba(22, 19, 17, 0.88) 0%, rgba(22, 19, 17, 0.52) 55%, rgba(22, 19, 17, 0.1) 100%)` on mobile (`<= 768px`) so hero copy reads cleanly without any solid box behind text.
  - `--gradient-dark: linear-gradient(135deg, #211F1D 0%, #3B302B 100%)` for subtle dark material depth in Our Space and Past Events.
- **Calm architectural geometry:** `4px` (`--radius`) on interactive buttons, language dropdown, category selector tabs, and Menu Book controls; `6px` (`--radius-card`) on borderless cards, map frame, visual stage, and photo tiles; `0px` on rectilinear `.event-card__category` labels, Animated Menu Book paper sheets, and `<dialog>` frames; `999px` pill shape reserved strictly for Our Space gallery filter tabs (`.space-filter`, borderless); `50%` circular radius reserved strictly for the `44px x 44px` `.social-circle` footer icon buttons. Menu product photographs (true 32-bit RGBA transparent PNGs) remain **borderless** so drinks, snacks, and bowls sit directly on warm surfaces.
- **No decorative shadows:** No drop shadows, glows, or glassmorphism anywhere. The only `box-shadow` in the stylesheet is the functional dual-ring `:focus-visible` indicator (`outline: 2px solid #F7F4EF` + `box-shadow: 0 0 0 5px #211F1D`) and the top skip-target focus bar on `main:focus`.

### 2.4 Typography

A single self-hosted variable typeface carries the entire brand across all four pages, matching NAKA's real Instagram voice ("Meet Naka.", "Hai, aku Naka."):

- **Font family:** `Instrument Sans` (`.woff2` variable font, `wght` `400-700`, `wdth` `75%-100%`, `font-display: swap`, fallback `Helvetica Neue, Arial, sans-serif`).
- **Hero & Display headlines:** Weight `600`, `font-stretch: 92%`, tight tracking `-0.036em` to `-0.038em`. Home `.hero-title` renders crisp white `#FFFFFF` `NAKA Coffee & Space` at `clamp(2.5rem, 5.2vw, 4.4rem)` over the directional hero scrim.
- **Section headlines:** Weight `600`, `font-stretch: 94%`, `line-height: 0.94`, `letter-spacing: -0.032em`.
- **Lead statements:** Weight `500`, `font-stretch: 97%`, `line-height: 1.32`, `letter-spacing: -0.018em`.
- **Body, navigation, labels, wordmarks:** Weight `400-600`, `font-stretch: 100%`, comfortable `1.65` body line height. All functional labels stay at or above `0.75rem` (`12px`).
- **Tabular numerals:** `font-variant-numeric: tabular-nums` is required on all menu prices (`K` values), item counts, event dates/times, opening hours, and WhatsApp phone numbers so columns align cleanly.

### 2.5 Official Logo System

Official supplied NAKA SVG assets are live in the project: an organic cursive `n` emblem topped with a small spiral and dot, paired with uppercase `NAKA COFFEE & SPACE`.

- **Asset files:** `assets/images/naka-mark.svg`, `assets/images/naka-logo-vertical.svg`, `assets/images/favicon.svg`, plus inline SVG lockups in HTML for crisp adaptive color inheritance.
- **Placement:**
  - Top-left Navbar and Mobile Menu header: horizontal lockup (`n` emblem + `NAKA COFFEE & SPACE`).
  - Shared Footer: stacked vertical lockup.
  - Browser favicon: `n` emblem on Cream `#F7F4EF` square.
- **Adaptive color rules:**
  - Unscrolled Terracotta Ink Navbar (`#8C3B00`): monochrome Cream `#F7F4EF` emblem and wordmark (`6.99:1` AA+).
  - Scrolled White Navbar (`.is-stuck`, `#FFFFFF`): `#BF5501` emblem + `#8C3B00` wordmark + `#292522` nav links.
  - Charcoal Mobile Menu (`#211F1D`): `#E88432` emblem + `#F7F4EF` wordmark.
  - Flat Terracotta Ink Footer (`#8C3B00`): monochrome Cream `#F7F4EF` stacked emblem and wordmark (`6.99:1` AA+).

---

## 3. Website Architecture (4 Static Pages)

The website is organized into **four static HTML pages** sharing one fixed header (5 links plus EN/ID language dropdown on desktop, hamburger `menu-toggle` drawer at `<= 960px`), one mobile navigation drawer, and one borderless flat solid Terracotta Ink footer. The legacy v1.0 Gallery section has been folded into **Our Space**, and Home's legacy Plan Your Visit and Find Us sections have been consolidated into a single **Visit Us (`#location`)** band.

1. **`index.html` (Home):**
   - Fixed Header (5 links + EN/ID dropdown on `> 960px`; hamburger `menu-toggle` drawer at `<= 960px`; brand logo links to top/home)
   - Full-Bleed Architectural Hero (`#top`: `hero-atmosphere.jpg` at `clamp(540px, 92svh, 880px)` with directional dark gradient scrim and bottom-left editorial overlay: meta, H1 `NAKA Coffee & Space`, 2-3 line description, `#A85327` `Explore Menu` CTA + plain `Get Directions ->` smooth-scroll link to `#location`)
   - Our Space (`#our-space`: Charcoal 5-photo borderless mosaic, borderless pill `All` / `Indoor` / `Outdoor` filter tabs, native `<dialog>` lightbox)
   - Menu Showcase Teaser (`#menu-preview`: Cream `#F7F4EF` band with 3 borderless Warm Stone `#EFECE6` category cards, real NAKA 32-bit RGBA product specimens, divider-free flex name-and-price rows, arrow `.text-link--arrow` links, and `Explore Full Menu` CTA)
   - Unified Visit Us & Outlet Facilities (`#location`: Warm Stone `#EFECE6` band combining verified Ciracas address, daily opening hours `09:00 - 23:00`, borderless `#FFFFFF` details card, `Get Directions` Google Maps CTA + `Ask on WhatsApp ->` link, borderless live Google Maps embed, and 5 borderless `#FFFFFF` `Outlet Facilities` cards)
   - Borderless Flat Terracotta Ink Footer (`#footer` / `#contact`)
2. **`menu.html` (Menu Showcase / Etalase):**
   - Tonal rhythm: Terracotta Ink `#8C3B00` Header -> Cream `#F7F4EF` Split Studio Showcase -> Charcoal `#211F1D` Animated Menu Book -> Terracotta Ink `#8C3B00` Footer
   - Fixed Header (5 links + EN/ID dropdown, `Menu` active via `aria-current="page"`)
   - **Part 1: Zero-Scroll 2-Column Split Studio Showcase (`.menu-studio`, Cream `#F7F4EF`):** Desktop `292px` sticky Left Category Rail (`.menu-rail`) with 8 borderless interactive category selector tabs (no `All` button; defaults to `Coffee`, supports `?category=` deep links), custom authored `1.5px` SVG category icons, right-aligned tabular counts, and tonal `#EFECE6` `#menu-book` jump link, paired with Right Interactive Stage & Ledger (`.menu-stage-col`) housing the full-width borderless Warm Stone `#EFECE6` visual stage (`.menu-visual-stage`) and divider-free 2-column menu list (`.menu-items-grid`) covering all **68 main items + 4 Coffee Add-Ons**
   - **Part 2: Full Animated NAKA Editorial Menu Book (`#menu-book`, Charcoal `#211F1D`):** Interactive 10-page Cream `#F7F4EF` Heyzine-style flipbook edition featuring all 9 extracted NAKA 32-bit RGBA product specimens, 6 desktop book states (`Page 01` closed cover, `Pages 02 - 03` through `Pages 08 - 09` open spreads, `Page 10` closing single page on `> 900px`; single-page `Page 01 / 10` to `Page 10 / 10` on `<= 900px`), dynamic layered paper-edge depth stacks, no visible Previous/Next buttons, direct pointer/touch drag-to-flip (3D `rotateY` turning leaf tracking cursor/finger live across the spine) and click-to-flip on left/right pages with subtle outer-corner lift/fold hover cue, bottom `1-10` range scrubber slider, chapter quick-jump buttons, keyboard Left/Right arrows on the focusable book stage, `#page/1`..`#page/10` hash support, and `Open Original Heyzine Flipbook` link
   - Borderless Flat Terracotta Ink Footer (`#footer` / `#contact`)
3. **`events.html` (Events):**
   - Tonal rhythm: Terracotta Ink `#8C3B00` Header -> Cream `#F7F4EF` Compact Hero & Upcoming Events -> Charcoal `#211F1D` Past Events Gallery -> Warm Stone `#EFECE6` Host Your Event -> Terracotta Ink `#8C3B00` Footer
   - Fixed Header (5 links + EN/ID dropdown, `Events` active via `aria-current="page"`)
   - Compact Cream Hero (`.events-hero`: heading, single-sentence intro, prototype schedule note without divider lines)
   - Upcoming Events (`#upcoming-events`: data-driven borderless Warm Stone `#EFECE6` cards sorted by nearest date, rectilinear `0px` category tags, `Intl.DateTimeFormat` dates with `tabular-nums`, pre-filled Bulk & Event Order WhatsApp CTAs, automatic empty state with `data-placeholder="instagram"` button)
   - Past Events (`#past-events`: Charcoal gallery receiving past dates automatically, wired to the shared native `<dialog>` lightbox)
   - Host Your Event (`#host-event`: Warm Stone `#EFECE6` split inviting birthday, team meeting, and community inquiries directly on WhatsApp paired with 3 borderless `#FFFFFF` format cards, zero forms, booking, or payments)
   - Borderless Flat Terracotta Ink Footer (`#footer` / `#contact`)
4. **`about.html` (About):**
   - Fixed Header (5 links + EN/ID dropdown, `About` active via `aria-current="page"`)
   - Visual-First Courtyard Hero (`#top`: 100svh unobstructed courtyard photo + divider-free Cream `.about-intro`)
   - Material Character (`section--materials`: Cream 4-swatch architectural board)
   - Designed to Linger (`section--courtyard-story`: Warm Stone `#EFECE6` single-photo split with borderless `space-communal-table.jpg`)
   - Borderless Flat Terracotta Ink Footer (`#footer` / `#contact`)

---

## 4. Page & Section Specifications

### 4.1 Shared Navigation Bar & Mobile Drawer

- **Desktop (`> 960px`):** Fixed borderless `.site-header` (`--header-height: 84px`) sits cleanly above page content. Starts as solid Terracotta Ink `#8C3B00` with monochrome Cream `#F7F4EF` logo and links, bookending the `#8C3B00` footer. Past `20px` scroll (`.is-stuck`), transitions to crisp White `#FFFFFF` with `#BF5501` emblem, `#8C3B00` wordmark, and `#292522` links.
- **5 Navigation Links + Language Dropdown:** `Menu`, `Our Space`, `Events`, `About`, `Visit Us` (ID: `Menu`, `Ruang Kami`, `Acara`, `Tentang`, `Kunjungi Kami`), followed by the EN/ID `.lang-dropdown` menu. The brand logo links back to home (`#top` on Home, `index.html` on other pages). Animated `1px` underline (`#F7F4EF` unscrolled, `#BF5501` scrolled). On `index.html`, scroll-spy highlights only `Our Space` while inside `#our-space` and `Visit Us` while inside `#location`, clearing `aria-current` elsewhere.
- **Mobile (`<= 960px`):** `.primary-nav` hides cleanly and the `44px` `Menu` hamburger toggle (`.menu-toggle`) activates in the single-row header so navigation never stacks or pushes the hero down. Opens a full-screen Charcoal `#211F1D` drawer with all 5 divider-free links, an EN/ID `.lang-switch`, focus trap, `inert` background, Escape close, and focus restoration.
- **No-JS Fallback:** Header becomes static and inline navigation wraps cleanly at `<= 960px`.

### 4.2 Home (`index.html`)

- **Hero (`#top`):** `.hero-stage` starts directly below the navbar (`padding-top: var(--header-height)`). `.hero-photo` frames `hero-atmosphere.jpg` full-bleed at `height: clamp(540px, 92svh, 880px)` (`clamp(540px, 90svh, 840px)` on tablet `<= 960px`, `clamp(540px, 88svh, 760px)` on mobile `<= 620px`) with a transparent directional dark scrim (`.hero-photo__scrim`: `90deg` left-to-right on desktop, `to top` at `<= 768px`, zero solid box behind text). `.hero-overlay` positions `.hero-content` (`max-width: 540px`) at the bottom-left with:
  - Eyebrow/meta: `Ciracas, East Jakarta · Open Daily 09:00 - 23:00`
  - H1: `NAKA Coffee & Space`
  - 2-3 line editorial description capturing the terracotta walls, exposed concrete, and open-air courtyard from morning coffee and focused work to relaxed evening meals
  - CTAs: Solid terracotta `#A85327` primary button (`Explore Menu` -> `menu.html`) and plain white text-link with arrow (`Get Directions ->` smooth-scrolling to `#location`).
- **Our Space (`#our-space`):** Charcoal `#211F1D` asymmetric 12-column mosaic displaying 5 borderless architectural concept visuals (`Coffee Bar`, `Indoor Seating`, `Terracotta Courtyard`, `Communal Pavilion`, `Garden Corner`), borderless pill `All` / `Indoor` / `Outdoor` filter tabs (`border-radius: 999px`, `aria-pressed`, `>= 44px` tap targets; active solid Terracotta Ink `#8C3B00`, inactive plain text), and a native `<dialog>` lightbox with Previous/Next and keyboard navigation.
- **Menu Showcase Teaser (`#menu-preview`):** Cream `#F7F4EF` showcase section displaying 3 borderless Warm Stone `#EFECE6` category cards (`Coffee & Signature`, `Snacks`, `Kitchen Mains`) with real NAKA 32-bit RGBA product specimens sitting directly on the warm surface (zero captions underneath images), divider-free `display: flex; justify-content: space-between` name-and-price rows using weight and color contrast (`#292522` name vs `#8C3B00` tabular price), simple arrow text-links (`.text-link--arrow` with `->`), and a primary `Explore Full Menu` CTA linking directly to `menu.html`.
- **Unified Visit Us & Outlet Facilities (`#location`):** Warm Stone `#EFECE6` section merging the former Plan Your Visit and Find Us sections into one cohesive, duplication-free band:
  - **Top 2-column split (`.location-layout`, stacking at `<= 960px`):** Left column presents `Visit Us` / `Kunjungi Kami`, a concise single-outlet intro, a borderless `#FFFFFF` `.location-details` card (`Area`: `Ciracas, East Jakarta`; `Address`: `Jl. Pengantin Ali No. 55, RT.4/RW.6, Ciracas, East Jakarta, DKI Jakarta 13740`; `Opening Hours`: `Daily, 09:00 - 23:00` in tabular numerals), and actions (`Get Directions` primary CTA opening `https://maps.app.goo.gl/RC8scp3rpt9zcupy8` + `Ask on WhatsApp ->` arrow text-link to `#contact`). Right column displays the borderless `#FFFFFF`-framed live Google Maps iframe embed (`NAKA Coffee & Space`).
  - **Bottom 2-column split (`.location-facilities`, stacking at `<= 960px`):** Left column shows `Outlet Facilities` heading and short subtitle; right column arranges a 2-column grid (`.facility-grid`, 1 column at `<= 760px`) of 5 borderless `#FFFFFF` `.facility-card` tiles with geometric line icons for confirmed Ciracas facilities:
    - `Indoor AC & Open-Air Courtyard`
    - `Free Wi-Fi & Power Outlets`
    - `Smoking & Non-Smoking Areas`
    - `Prayer Room (Mushola)`
    - `Parking Area` (motorcycles and cars)

### 4.3 Menu Showcase (`menu.html`)

**Purpose:** Give visitors an immediate, zero-scroll architectural menu browser paired with an interactive 10-page editorial Menu Book so they can explore everything NAKA serves before visiting, without any e-commerce clutter.

- **Browse-only strictly:** Zero cart icons, zero quantity pickers, zero "Order Now" or checkout buttons.
- **Tonal Rhythm:** Terracotta Ink `#8C3B00` Header -> Cream `#F7F4EF` Split Studio Showcase -> Charcoal `#211F1D` Animated Menu Book -> Terracotta Ink `#8C3B00` Footer.
- **Exact Verified Menu Tally (68 main items + 4 Coffee Add-Ons across 8 categories):**
  - Sourced directly from NAKA's official 10-page Heyzine menu book (`https://heyzine.com/flip-book/d3431d27da.html`):
    - `Coffee`: 6 items + 4 Coffee Add-Ons
    - `Cold Brew`: 7 items
    - `Signature Coffee`: 11 items
    - `More Drinks`: 15 items
    - `Snacks`: 14 items
    - `Nusantara`: 5 items
    - `Donburi`: 5 items
    - `Ramen`: 5 items
- **Part 1: Zero-Scroll 2-Column Split Studio Showcase (`.menu-studio`, Cream `#F7F4EF` ground, directly below the fixed header via `padding-top: var(--header-height)`):**
  - **Left Category Rail (`.menu-rail`, desktop `292px` sticky sidebar):**
    - Compact `Menu` header, confirmed daily hours (`09:00 - 23:00`), and `Prices in K IDR`.
    - **8 borderless interactive category selector tabs** (`Coffee`, `Cold Brew`, `Signature Coffee`, `More Drinks`, `Snacks`, `Nusantara`, `Donburi`, `Ramen`) with **no `All` button**. Defaults to `Coffee` active on initial load and supports `?category=` deep links from Home (`#menu-preview`).
    - Each tab pairs a **custom authored `1.5px` architectural SVG category icon** (adaptive monochrome Cream/Charcoal/Terracotta, zero emoji) with the category title and right-aligned tabular item count (`font-variant-numeric: tabular-nums`).
    - Includes a borderless Warm Stone `#EFECE6` jump link down to `#menu-book`.
    - **Responsive Grid Adaptation:** Adapts into a `4x2` tonal `#EFECE6` icon grid on tablet (`<= 960px`) and a compact `2x4` tonal icon grid (`>= 48px` tap targets) on mobile (`<= 620px`) stacked cleanly above the visual stage.
  - **Right Interactive Stage & Ledger (`.menu-stage-col`):**
    - Opens with a **full-width borderless visual stage (`.menu-visual-stage`)** on Warm Stone `#EFECE6` displaying the active category's real extracted NAKA 32-bit RGBA transparent PNG product specimen sitting cleanly and directly on the warm surface.
    - Switching categories updates the visual stage instantaneously in place with a subtle settle transition; `Snacks` renders a paired borderless specimen layout combining `menu-snacks.png` + `menu-takoyaki.png`. Strictly zero captions underneath product images, zero box frames, and zero decorative shadows.
    - Directly above a **divider-free 2-column menu list (`.menu-items-grid`)** with flex-aligned item names and right-aligned tabular prices (`K`) in Terracotta Ink (`#8C3B00`), plus borderless Warm Stone `#EFECE6` Coffee subgroups and the 4 Coffee Add-Ons tray under `Coffee`.
- **Part 2: Full Animated NAKA Editorial Menu Book (`#menu-book`, Charcoal `#211F1D` studio table band above the `#8C3B00` footer):**
  - Full interactive 10-page Heyzine-style flipbook edition (`https://heyzine.com/flip-book/d3431d27da.html#page/1`) redesigned in NAKA's Cream `#F7F4EF` paper, Charcoal binding crease, Terracotta Ink `#8C3B00`, `Instrument Sans`, and all 9 extracted NAKA 32-bit RGBA transparent PNG product specimens rendered **borderless** directly on the warm Cream paper.
  - **Desktop (`> 900px`) 6 Book States covering all 10 pages:**
    1. `Page 01` (Closed Front Cover centered on the Charcoal desk with right-edge paper stack)
    2. `Pages 02 - 03` (Open spread: Coffee + Based Cold Brew)
    3. `Pages 04 - 05` (Open spread: Signature Coffee + More Drinks)
    4. `Pages 06 - 07` (Open spread: Snacks + More Snacks)
    5. `Pages 08 - 09` (Open spread: Nusantara + Donburi)
    6. `Page 10` (Closing single page: Ramen with left-edge paper stack)
  - **Mobile & Tablet (`<= 900px`):** Single-page flip mode (`Page 01 / 10` to `Page 10 / 10`) for crisp legibility (`>= 12px` floor) and zero horizontal overflow from `320px` up.
  - **Heyzine-Style Flipbook Controls & 3D Page-Flip Interaction:** Zero visible Previous/Next buttons; pages turn via **direct pointer/touch drag-to-flip** (3D perspective `rotateY` turning leaf tracks cursor/finger live across the spine, respecting `prefers-reduced-motion: reduce`) and **click-to-flip** on left/right pages with a subtle outer-corner lift/fold hover cue, alongside dynamic layered paper page-edge depth stacks on each side, an interactive bottom `1-10` range scrubber slider with tabular page readout, chapter quick-jump buttons, keyboard Left/Right arrow keys on the focusable book stage, `#page/1`..`#page/10` deep-link hash support, and a direct `Open Original Heyzine Flipbook` reference link in the book header.

### 4.4 Events (`events.html`)

- **Compact Cream Hero (`#top`, `.events-hero`):** Starts directly below the fixed navbar (`padding-top: var(--header-height)`) on Cream `#F7F4EF` with a concise heading (`Events at NAKA` / `Acara di NAKA`), a single-sentence summary, and a transparent prototype schedule disclosure note separated by whitespace rather than horizontal rules.
- **Upcoming Events (`#upcoming-events`, Cream `#F7F4EF`):** Driven from the single `NAKA_EVENTS` array in `assets/js/main.js`, filtered to current/future dates and sorted ascending by nearest date. Each borderless Warm Stone `#EFECE6` `.event-card` displays a concept poster, `0px`-radius `.event-card__category` tag, title, localized date via `Intl.DateTimeFormat` paired with time in `tabular-nums`, short description, and a primary `Chat on WhatsApp` CTA pointing to Bulk & Event Order (`+62 812 0000 0002`, dummy number) with pre-filled localized inquiry text. When no upcoming events exist, `.events-empty` (borderless Warm Stone `#EFECE6`) displays `"No upcoming events yet. Follow our Instagram for updates."` with an Instagram button wired to `data-placeholder="instagram"`.
- **Past Events (`#past-events`, Charcoal `#211F1D`):** Receives events automatically once their date passes, displayed in a 2-column `.past-events-grid` (stacking at `<= 760px`) reusing borderless `.space-shot` framing and the native `<dialog class="lightbox-dialog">` viewer.
- **Host Your Event (`#host-event`, Warm Stone `#EFECE6`):** Asymmetric two-column `.host-layout` inviting birthdays, team meetings, and community gatherings via WhatsApp Bulk & Event Order (`.button--primary`) alongside a `See Location & Map` `.text-link` and 3 borderless `#FFFFFF` `.host-format` cards. Zero forms, online bookings, or payments.

### 4.5 About (`about.html`)

- **Courtyard Hero (`#top`):** `.about-stage` begins directly below the navbar (`padding-top: var(--header-height)`) with 100% unobstructed full-bleed `space-terracotta-courtyard.jpg` at `calc(100svh - var(--header-height))`, followed by the minimalist divider-free Cream `#F7F4EF` `.about-intro` band (`Discover NAKA`, concise intro, prototype business-story note, and understated `.text-link` actions without stacked button rows).
- **Material Character (`section--materials`):** Cream `#F7F4EF` editorial intro paired with the 4-swatch borderless `.material-band` (`Terracotta`, `Black Steel`, `Concrete`, `Greenery`) labelled via Charcoal `.material__tag` chips.
- **Designed to Linger (`section--courtyard-story`):** Warm Stone `#EFECE6` asymmetric `.courtyard-split` pairing borderless `space-communal-table.jpg` on the left beside concise story copy, `See All Space Views` primary button, and `Back to Home` `.text-link` on the right.

### 4.6 Shared Borderless Flat Solid Terracotta Ink Footer (`.site-footer`)

Shared across `index.html`, `menu.html`, `events.html`, and `about.html` on flat solid Terracotta Ink `#8C3B00` without horizontal divider borders:

- **Column 1 (`Brand & Follow Us`):** Monochrome Cream `#F7F4EF` stacked vertical NAKA logo, concise Warm Cream Muted `#F9E5D2` description, and `44px x 44px` circular Instagram and TikTok icon buttons (`.social-circle`: Cream fill with `#8C3B00` glyphs, stepping to Charcoal `#211F1D` fill with Cream glyphs on hover; opening the honest pending-link `<dialog>` until official URLs are confirmed).
- **Column 2 (`Contact`, `#contact`):** Divider-free rows with subtle translucent hover highlight (`rgba(247, 244, 239, 0.1)`) featuring two direct `https://wa.me/...` WhatsApp lines (`Customer Service` `+62 812 0000 0001` and `Bulk & Event Order` `+62 812 0000 0002`, tabular numerals, prototype dummy numbers disclosed), one clickable Google Maps Location row (`Jl. Pengantin Ali No. 55, Ciracas, East Jakarta`), and a concise Warm Cream Muted prototype disclosure note.
- **Bottom Legal Bar (`.footer-bottom`):** Copyright line (`© 2026 NAKA Coffee and Space.`) and pre-launch prototype disclosure separated by generous top margin (`clamp(44px, 5.5vw, 68px)`).

---

## 5. Layout, Responsive Behavior & Accessibility

- **Container & Fluid Spacing:** Centered `.page-shell` capped at `1240px` with fluid gutters `clamp(20px, 4.8vw, 64px)` and generous section padding `clamp(80px, 8.5vw, 110px)` (`56px` on mobile `<= 620px`).
- **Breakpoints:**
  - `> 960px` (Desktop): Inline 5-link navigation + EN/ID dropdown, 12-column Our Space mosaic, 3-column Menu Showcase Teaser, 2-column Visit Us split + 2-column Outlet Facilities grid, 2-column Menu Split Studio Showcase (`292px` sticky `.menu-rail` + `.menu-stage-col` with 2-column `.menu-items-grid`), 2-column Upcoming and Past Events grids, 2-column Host Your Event split, 4-column material board, 2-column footer (`Brand & Follow Us` + `Contact`).
  - `<= 960px` (Tablet): Mobile `Menu` hamburger toggle replaces inline nav so the header stays single-row; split layouts (`.location-layout`, `.location-facilities`, `.host-layout`, `.about-layout`, `.courtyard-split`, `.menu-preview-grid`) stack; `.menu-rail` adapts into a `4x2` tonal icon grid above `.menu-visual-stage`; material board shifts to 2 columns; footer stays 2 balanced columns (`Brand & Follow Us` + `Contact`).
  - `> 900px` vs `<= 900px` (Animated Menu Book `#menu-book`): Renders 6 Heyzine-style book states above `900px` (`Page 01` centered closed cover with right-edge paper stack, 4 open spreads `Pages 02 - 03` through `Pages 08 - 09`, and `Page 10` closing single page with left-edge paper stack), switching to single-page flip mode (`Page 01 / 10` to `Page 10 / 10`) at `<= 900px` to preserve `>= 12px` typography and zero overflow.
  - `<= 768px`: Home Hero directional dark scrim switches from `90deg` left-to-right to `to top` so mobile text stays crisp above the entrance photo.
  - `<= 760px`: Outlet Facilities grid, Upcoming Events, Past Events, and Coffee menu subgroups collapse to a single column.
  - `<= 620px` (Mobile): Single-column space mosaic, stacked CTAs, `.menu-rail` adapts into a compact `2x4` tonal icon grid (`>= 48px` tap targets) above `.menu-visual-stage` with single-column menu list, single-column footer stack.
  - `<= 380px` (Small mobile): Compact header wordmark spacing (`--gutter: 16px`); zero horizontal overflow down to `320px`.
- **WCAG 2.2 AA Targets:**
  - All text pairings mathematically verified `>= 4.5:1` (`>= 3:1` for large graphics/UI controls).
  - Keyboard operable navigation, EN/ID language dropdown, pill space filters, category selector tabs, Animated Menu Book, mobile drawer, lightbox, and dialogs with dual-ring `:focus-visible` outlines.
  - Touch targets `>= 44px x 44px` across all buttons, filters, nav links, and social icon circles (`>= 48px` on mobile `2x4` menu category tabs).
  - Full `prefers-reduced-motion: reduce` support (including disabling 3D `rotateY` page flips and arrow hover motion), semantic HTML5 landmarks, descriptive `alt` text, and readable layout at `200%` zoom.
- **Editorial Copy Standard:** Bilingual English and Indonesian (`EN` / `ID`) UI copy managed via `assets/js/i18n.js` with `localStorage` persistence and localized event dates via `Intl.DateTimeFormat`. Never use em dashes (U+2014) in UI copy or examples; use colons, commas, parentheses, middle dots, or hyphens instead.

---

## 6. Verified Facts vs. Pending Placeholders

| Information / Asset | Status | Source / Notes |
| :--- | :--- | :--- |
| Official NAKA SVG Logo & Favicon | **Confirmed** | Official supplied assets (`naka-mark.svg`, `naka-logo-vertical.svg`, `favicon.svg`). |
| Address & Google Maps Destination | **Confirmed** | `Jl. Pengantin Ali No. 55, RT.4/RW.6, Ciracas, East Jakarta, DKI Jakarta 13740` (`https://maps.app.goo.gl/RC8scp3rpt9zcupy8`, live iframe embed in `#location`). |
| Daily Operating Hours | **Confirmed** | `Daily, 09:00 - 23:00` (from official NAKA menu cover). |
| Outlet Facilities | **Confirmed** | Single-outlet Ciracas facilities displayed inside `#location`: Indoor AC & Open-Air Courtyard, Free Wi-Fi & Power Outlets, Smoking & Non-Smoking Areas, Prayer Room (Mushola), and Parking Area (motorcycles and cars). |
| Complete 8-Category Menu & Prices | **Confirmed** | **68 main items + 4 Coffee Add-Ons** (`6 Coffee + 4 Add-Ons`, `7 Cold Brew`, `11 Signature Coffee`, `15 More Drinks`, `14 Snacks`, `5 Nusantara`, `5 Donburi`, `5 Ramen`), priced in thousands IDR (`K`), from NAKA's official 10-page Heyzine menu book (`https://heyzine.com/flip-book/d3431d27da.html`). |
| Product Specimen Photography | **Confirmed** | All 9 real NAKA 32-bit RGBA drink and food product specimens extracted from the official 10-page Heyzine menu PDF (including paired `menu-snacks.png` + `menu-takoyaki.png` for Snacks). |
| Architectural Space Photography | **Pending** | Owner-approved architectural concept visuals (`hero-atmosphere.jpg`, `space-*.jpg`) are displayed with explicit disclosure notes pending official NAKA shoot. |
| Events Schedule & Posters | **Pending** | Sample upcoming and past entries in `NAKA_EVENTS` (`events.html`) using concept space visuals are clearly labelled as prototype examples until official NAKA dates and posters are confirmed. |
| WhatsApp Numbers | **Pending** | Dummy prototype numbers (`+62 812 0000 0001`, `+62 812 0000 0002`) clearly labelled in UI and HTML comments. |
| Instagram & TikTok URLs | **Pending** | Circular footer buttons and the Events empty-state button open the honest pending-link `<dialog>` until official URLs are supplied. |
| Official Business Story / History | **Pending** | Short factual architectural summary with explicit disclosure note on `about.html`. No invented founding date, awards, or testimonials. |

---

## 7. Technical Design Tokens

```css
:root {
  --color-brand: #BF5501;
  --color-brand-light: #E88432;
  --color-brand-ink: #8C3B00;
  --color-brand-strong: #A34600;
  --color-brand-deep: #7A3200;
  --color-terracotta-cta: #A85327;
  --color-brand-muted: #F9E5D2;
  --color-charcoal: #211F1D;
  --color-charcoal-soft: #3B302B;
  --color-cream: #F7F4EF;
  --color-beige: #EFECE6;
  --color-surface: #FFFFFF;
  --color-text-dark: #292522;
  --color-text-light: #F7F4EF;
  --color-text-muted-dark: #4A433C;
  --color-text-muted-light: #CBBFB3;
  --color-olive: #7C8655;
  --color-olive-deep: #6D784A;
  --color-line-dark: rgba(41, 37, 34, 0.22);
  --color-line-light: rgba(247, 244, 239, 0.22);
  --gradient-brand: linear-gradient(135deg, #A34600 0%, #7A3200 100%);
  --gradient-dark: linear-gradient(135deg, #211F1D 0%, #3B302B 100%);
  --content-width: 1240px;
  --gutter: clamp(20px, 4.8vw, 64px);
  --section-space: clamp(80px, 8.5vw, 110px);
  --header-height: 84px;
  --radius: 4px;
  --radius-card: 6px;
  --focus-inner: #F7F4EF;
  --focus-outer: #211F1D;
}
```

---

## 8. Design Acceptance Checklist

- [x] Official NAKA SVG lockups follow adaptive color rules across `#8C3B00`, `#FFFFFF`, and `#211F1D` grounds.
- [x] Warm borderless tonal palette (`#F7F4EF` Cream, `#EFECE6` Warm Stone, `#FFFFFF` Card Surface, `#A85327` Hero CTA, `#8C3B00` Terracotta Ink, `#211F1D` Charcoal) replaces rigid divider lines and heavy box borders across all 4 pages and the shared footer.
- [x] Single self-hosted variable `Instrument Sans` typography with tabular numerals for menu prices, event dates/times, opening hours, and phone numbers.
- [x] 4-page static architecture (`index.html`, `menu.html`, `events.html`, `about.html`) with 5 consistent navigation links (`Menu`, `Our Space`, `Events`, `About`, `Visit Us`) plus EN/ID language switcher, mobile hamburger drawer (`<= 960px`), logo linking to home, and shared borderless 2-column Terracotta Ink footer (`Brand & Follow Us` + `Contact`).
- [x] Home (`index.html`) features the full-bleed architectural entrance hero (`clamp(540px, 92svh, 880px)`) with directional dark gradient scrim (`90deg` desktop / `to top` `<= 768px`), bottom-left editorial overlay (`#A85327` `Explore Menu` + `Get Directions ->`), Our Space borderless pill filters (`All` / `Indoor` / `Outdoor`), Cream `#menu-preview` with borderless `#EFECE6` cards and arrow text-links, and unified Warm Stone `#EFECE6` Visit Us (`#location`) combining verified Ciracas address, daily hours `09:00 - 23:00`, live Google Maps embed, and 5 borderless `#FFFFFF` Outlet Facilities cards.
- [x] Events (`events.html`) follows the tonal rhythm Terracotta Ink Header -> Cream Compact Hero & Upcoming Events (borderless `#EFECE6` cards) -> Charcoal Past Events Gallery (native `<dialog>` lightbox) -> Warm Stone Host Your Event (borderless `#FFFFFF` format cards) -> Terracotta Ink Footer, powered by a single event array with automatic past-event rollover, localized `Intl.DateTimeFormat` dates, WhatsApp-only actions, and an automatic empty state with `data-placeholder="instagram"`.
- [x] Menu (`menu.html`) follows the two-part browse-only architecture (Terracotta Ink Header -> Cream `.menu-studio` Split Studio Showcase -> Charcoal `#menu-book` Animated 10-Page Editorial Menu Book -> Terracotta Ink Footer) covering all **68 main items + 4 Coffee Add-Ons** across 8 categories with borderless tonal category tabs, Warm Stone `.menu-visual-stage`, divider-free 2-column flex menu list with tabular `K` prices, and Heyzine-style 3D `rotateY` flipbook.
- [x] Zero decorative shadows, bilingual EN/ID UI copy via `assets/js/i18n.js`, and zero em dashes in UI copy or documentation.
- [x] Confirmed facts and pending prototype placeholders are cleanly separated and honestly disclosed.
