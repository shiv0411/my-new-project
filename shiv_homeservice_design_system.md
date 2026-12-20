---
name: "Shiv HomeService — Crisp Workshop"
description: "A warm, craft-focused light-mode design system for Shiv HomeService, pairing brick crimson and warm chalk surfaces with crisp workshop geometry and transparent pricing typography."
---

## Overview

Shiv HomeService is built for homeowners and renovators who want dependable plumbing, electrical, and carpentry work without guesswork or hidden callout fees. The aesthetic is **Crisp Workshop**: warm chalk surfaces paired with brick crimson action anchors, ochre craft accents, sharp 6px corners, and hairline tonal borders. Everything reads like a clean, well-organized trade specification sheet—direct, trustworthy, and immediately actionable.

## Colors

The palette pairs a grounded **Brick Crimson** primary for booking actions and key trust signals with a **Warm Chalk** canvas (`#FBF9F6`) and **Ochre** secondary accent for availability badges, trade tags, and warranty highlights.

- **Primary (`primary` / `primary-container`):** Anchors primary booking buttons, active trade tabs, and key brand marks.
- **Secondary (`secondary`):** Highlights live arrival windows, warranty badges, and trade category accents.
- **Surfaces (`surface` → `surface-container-low` → `surface-container`):** Step gently from warm chalk to soft stone to separate catalog sections and expandable service cards without heavy drop shadows.
- **Semantic Status:** `success` indicates verified technicians and available today slots; `warning` marks urgent or same-day surcharge windows.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  light:
    primary: "#760009"
    on-primary: "#FFFFFF"
    primary-container: "#991B1B"
    on-primary-container: "#FFFFFF"
    secondary: "#9B4500"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFE2D5"
    on-secondary-container: "#532200"
    tertiary: "#003A5C"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F6"
    on-background: "#1B1C1A"
    surface: "#FBF9F6"
    surface-dim: "#DBDAD7"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F0"
    surface-container: "#EFEEEB"
    surface-container-high: "#EAE8E5"
    surface-container-highest: "#E4E2DF"
    on-surface: "#1B1C1A"
    surface-variant: "#FEDAD6"
    on-surface-variant: "#59413E"
    outline: "#8D706D"
    outline-variant: "#E1BFBB"
    inverse-surface: "#30312F"
    inverse-on-surface: "#F2F0ED"
  dark:
    primary: "#FFB4AC"
    on-primary: "#690007"
    primary-container: "#991B1B"
    on-primary-container: "#FFAAA1"
    secondary: "#FFB68E"
    on-secondary: "#532200"
    secondary-container: "#AB4C00"
    on-secondary-container: "#FFE2D5"
    tertiary: "#94CCFF"
    on-tertiary: "#003352"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131412"
    on-background: "#E4E2DF"
    surface: "#131412"
    surface-dim: "#131412"
    surface-bright: "#393938"
    surface-container-lowest: "#0E0E0D"
    surface-container-low: "#1B1C1A"
    surface-container: "#1F201E"
    surface-container-high: "#2A2A28"
    surface-container-highest: "#343533"
    on-surface: "#E4E2DF"
    surface-variant: "#59413E"
    on-surface-variant: "#E1BFBB"
    outline: "#A88A86"
    outline-variant: "#59413E"
    inverse-surface: "#E4E2DF"
    inverse-on-surface: "#30312F"
```

## Typography

**Outfit** provides friendly, architectural geometry for headlines and service titles. **Instrument Sans** handles body copy, scope checklists, and UI controls with high legibility. **Source Code Pro** formats transparent pricing figures, arrival windows, and service codes with `tabular-nums` alignment. Every level above `32px` defines a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: "Outfit"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.01em
  title-lg:
    fontFamily: "Outfit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0em
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0em
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0em
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0em
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.02em
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0em
```

## Layout & Spacing

Desktop screens use a centered **Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) with 24px horizontal page margins and a 12-column responsive structure that collapses cleanly to 1 column on mobile (`< 640px`) and 2 columns on tablet (`768px`). Spacing follows an 8px base rhythm, keeping internal component padding (`8px`–`24px`) distinct from section breathing room (`48px`–`64px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface stepping** (`surface` → `surface-container-low` → `surface-container-lowest`) paired with crisp **1px hairline outlines** (`outline-variant`). Interactive service cards and booking drawers may add a subtle, tight ambient shadow (`0 2px 8px rgba(27, 28, 26, 0.06)`) on hover or open state. Heavy drop shadows, glassmorphism (`backdrop-blur`), and decorative left-border accent stripes are forbidden.

## Shapes

The **Crisp Workshop** shape language uses sharp, purposeful `6px` corners on buttons, inputs, and service cards, stepping down to `4px` for compact badges and tags, and `12px` only for hero media frames and modal dialogs.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and functional. Button hovers and tab switches land in `120ms`; expandable service scope panels and booking modals decelerate smoothly in `220ms`. Only `transform`, `opacity`, and `color` animate—no layout-shifting transitions or looping decorative animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct Craftsman—plain-spoken, practical, and transparent. State exact starting prices, estimated durations, and what is included without marketing fluff ("Reimagine", "Seamlessly", "Elevate").
- **Capitalisation:** Sentence case for headings, buttons, and service descriptions; Title Case for brand and trade names (Shiv HomeService, Plumbing, Electrician, Carpenter).
- **Button labels:** Verb-first action phrases (`Book Plumbing Visit`, `View Included Tasks`, `Confirm Slot`)—never generic `Submit` or `OK`.
- **Numbers & guarantees:** Show upfront base rates (`$49` / `₹499` style—let's use clear `$` USD or local-friendly format; since user didn't specify currency, USD `$` or `₹` works—actually "shiv homeservice" sounds Indian/global, let's use `$` or `₹`? Wait: `₹` is super authentic for "Shiv HomeService", or `$` is standard; let's use `₹` or `$` consistently—actually `₹` (e.g., `₹399 visit`, `₹799`) is super grounded for Shiv HomeService! Let's stick to `₹` with `tabular-nums` and clear arrival windows like `90-min arrival` and `90-day workmanship warranty`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
