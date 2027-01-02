---
name: "Kredens"
description: "A crisp, light-first mobile design system for shared household grocery inventory tracking with fast tag filtering and expiration clarity."
---

## Overview

**Kredens** is built for shared households who cook together and need an instant, zero-clutter view of what is in the kitchen, how much is left, where it lives, and what needs to be used first. The visual language is **Crisp Ledger**: flat, sea-salt light surfaces paired with deep coastal teal actions, warm mustard highlights for approaching expirations, and 1px hairline borders that keep dense grocery rows scannable at a glance.

## Colors

The palette pairs a deep coastal teal primary (`#00414C` / `#175966`) with a warm mustard secondary (`#815500` / `#C98A1A`) on crisp sea-salt neutral surfaces (`#F8F9FA` / `#FFFFFF`). Semantic status roles communicate expiration urgency and stock health without decorative noise—always paired with an icon or text label.

- **Primary:** Deep teal for active filter tags, primary CTAs, and active navigation states.
- **Secondary / Accent:** Warm mustard for "Expiring Soon" indicators and low-stock highlights.
- **Error:** Crisp crimson for expired items and destructive actions.
- **Success:** Fresh herb green for well-stocked, fresh items.

```yaml
colors:
  accent: "#C98A1A"
  success: "#236B42"
  on-success: "#FFFFFF"
  success-container: "#D6F2E0"
  on-success-container: "#0B3D22"
  warning: "#9A5B00"
  on-warning: "#FFFFFF"
  warning-container: "#FFE8C2"
  on-warning-container: "#4A2800"
  light:
    primary: "#00414C"
    on-primary: "#FFFFFF"
    primary-container: "#175966"
    on-primary-container: "#D7F6FF"
    secondary: "#815500"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEEDC"
    on-secondary-container: "#442B00"
    tertiary: "#573207"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFEEE1"
    on-tertiary-container: "#2D1600"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8F9FA"
    on-background: "#191C1D"
    surface: "#F8F9FA"
    surface-dim: "#D9DADB"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F4F4"
    surface-container: "#EDEEEF"
    surface-container-high: "#E7E8E9"
    surface-container-highest: "#E1E3E3"
    on-surface: "#191C1D"
    surface-variant: "#DBE4E7"
    on-surface-variant: "#40484B"
    outline: "#70787B"
    outline-variant: "#BFC8CB"
    inverse-surface: "#2E3132"
    inverse-on-surface: "#EFF1F2"
    inverse-primary: "#95D0DF"
  dark:
    primary: "#95D0DF"
    on-primary: "#00363F"
    primary-container: "#175966"
    on-primary-container: "#D7F6FF"
    secondary: "#FFB94D"
    on-secondary: "#442B00"
    secondary-container: "#624000"
    on-secondary-container: "#FFEEDC"
    tertiary: "#F6BB86"
    on-tertiary: "#4B2800"
    tertiary-container: "#653E13"
    on-tertiary-container: "#FFEEE1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111415"
    on-background: "#E1E3E3"
    surface: "#111415"
    surface-dim: "#111415"
    surface-bright: "#373A3A"
    surface-container-lowest: "#0C0F10"
    surface-container-low: "#191C1D"
    surface-container: "#1D2021"
    surface-container-high: "#272A2B"
    surface-container-highest: "#323536"
    on-surface: "#E1E3E3"
    surface-variant: "#40484B"
    on-surface-variant: "#BFC8CB"
    outline: "#899295"
    outline-variant: "#40484B"
    inverse-surface: "#E1E3E3"
    inverse-on-surface: "#2E3132"
    inverse-primary: "#286673"
```

## Typography

A **Friendly Geometric** pairing balances approachable household warmth with tabular precision: **Nunito** for screen titles and metric callouts, **Commissioner** for crisp item names, tags, and controls, and **Source Code Pro** for monospace quantity counts and expiration dates.

```yaml
typography:
  display-lg:
    fontFamily: "Nunito"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Nunito"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Nunito"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Nunito"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Nunito"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first **Fluid Grid** built for a `390px` viewport with a **Crisp Compact** density so 5–7 grocery items remain scannable above the fold. Spacing follows a strict `4px` base step (`16px` page margins, `10px–12px` card padding, `8px` vertical row gaps).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

**Crisp Ledger** uses flat, high-clarity surfaces separated by `1px` low-contrast hairline borders (`outline-variant`) and subtle tonal steps (`surface` -> `surface-container-lowest` for item cards -> `surface-container-low` for summary strips). Avoid drop shadows on cards; reserve subtle elevation only for sticky bottom navigation and modal/sheet overlays.

## Shapes

Structured, practical geometry: `10px` radius for inventory cards and metric containers, `8px` radius for filter tags and stepper controls, `6px` for inline location/expiry badges, and `9999px` only for circular icon buttons and status dots.

```yaml
rounded:
  xs: 6px
  sm: 8px
  DEFAULT: 10px
  md: 10px
  lg: 14px
  xl: 18px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and tactile. Tapping a tag filter or `+`/`-` count stepper responds within `100ms` so adjusting quantities feels effortless. Sheets and drawers enter with a smooth deceleration curve and exit faster. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Crisp, practical, kitchen-savvy. Never cute or wordy.
- **Capitalisation:** Sentence case for headings, buttons, and tag labels; title case for proper grocery item names (`Parmigiano Reggiano`, `Heirloom Tomatoes`).
- **Terminology:** Use `Fridge`, `Freezer`, `Pantry`, `Counter` for storage locations; `Expiring soon`, `Expired`, `Fresh` for shelf life; `Qty` or numeric unit counts (`2x`, `500g`, `1 bunch`).
- **Action Labels:** Specific verb phrases (`Add item`, `Clear filters`, `Use first`).
- **Dates & Counts:** Tabular monospace counts and concise relative expiry (`2d left`, `Today`, `Jan 14`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
