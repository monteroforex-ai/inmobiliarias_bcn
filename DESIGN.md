---
name: Ethereal Estate
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#040505'
  on-primary: '#ffffff'
  primary-container: '#1e1e1e'
  on-primary-container: '#878585'
  inverse-primary: '#c8c6c5'
  secondary: '#85513d'
  on-secondary: '#ffffff'
  secondary-container: '#fdbaa0'
  on-secondary-container: '#794834'
  tertiary: '#030404'
  on-tertiary: '#ffffff'
  tertiary-container: '#1d1e1d'
  on-tertiary-container: '#858683'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1b1b1c'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdbce'
  secondary-fixed-dim: '#fab79e'
  on-secondary-fixed: '#341103'
  on-secondary-fixed-variant: '#693b28'
  tertiary-fixed: '#e3e2e0'
  tertiary-fixed-dim: '#c7c6c4'
  on-tertiary-fixed: '#1a1c1a'
  on-tertiary-fixed-variant: '#464745'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  bone-white: '#FAF9F6'
  charcoal: '#1E1E1E'
  terracotta-stone: '#C1856E'
  warm-gray: '#F5F5F5'
typography:
  display-lg:
    fontFamily: ebGaramond
    fontSize: 64px
    fontWeight: '500'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: ebGaramond
    fontSize: 48px
    fontWeight: '500'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: ebGaramond
    fontSize: 36px
    fontWeight: '500'
    lineHeight: 44px
  headline-md:
    fontFamily: ebGaramond
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  title-lg:
    fontFamily: montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: 0.05em
  body-lg:
    fontFamily: montserrat
    fontSize: 18px
    fontWeight: '300'
    lineHeight: 32px
  body-md:
    fontFamily: montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  caption:
    fontFamily: montserrat
    fontSize: 11px
    fontWeight: '400'
    lineHeight: 14px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  max-width: 1440px
---

## Brand & Style
The design system embodies a "Luxury meets Technology" narrative, blending the tactile elegance of high-end editorial magazines with the precision of modern digital interfaces. It is crafted for a discerning audience that values architectural integrity and seamless efficiency.

The aesthetic follows a **Minimalist** and **Refined** movement. It prioritizes expansive white space (negative space as a luxury), a rigid architectural grid, and thin, deliberate strokes. Every element is designed to feel curated rather than manufactured, evoking an emotional response of calm, exclusivity, and professional mastery.

## Colors
The palette is rooted in architectural materials: bone white stone, charcoal steel, and warm terracotta accents.

- **Primary (Charcoal):** Used for typography and structural borders to provide weight and clarity.
- **Secondary (Stone):** A subtle metallic-leaning earth tone used for interactive accents and high-end highlights.
- **Tertiary/Background (Bone White):** The canvas of the application, providing a soft, sophisticated alternative to pure white.
- **Neutral (Warm Gray):** Reserved for subtle container backgrounds and low-contrast UI dividers.

## Typography
The typographic system relies on a high-contrast pairing. **EB Garamond** provides an authoritative, editorial voice for headlines, utilizing its elegant serifs to convey history and prestige. 

**Montserrat** is used for body text and navigation to ensure modern readability. It should be set with generous line heights and tracking (letter spacing) in its uppercase label forms to maintain an airy, sophisticated feel. Use "Light" (300) weight for long-form body copy to emphasize the premium aesthetic.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop and a fluid model on mobile. A 12-column grid with generous 64px margins on desktop creates a "gallery" effect, framing content like art.

Spacing should be used aggressively to separate disparate ideas. Use 80px to 120px vertical sections to allow photography to breathe. Interactive components utilize a consistent 8px base unit, but global layout elements should prioritize optical balance over tight density.

## Elevation & Depth
In alignment with the minimalist real estate aesthetic, depth is created through **Tonal Layers** and **Low-contrast Outlines** rather than heavy shadows.

- **Surfaces:** Use `#F5F5F5` (Warm Gray) to distinguish secondary containers from the primary `#FAF9F6` background.
- **Lines:** Use 1px charcoal borders with 10-15% opacity to define sections.
- **Shadows:** When necessary for interactivity (e.g., a floating property filter), use an extremely diffused, low-opacity shadow (e.g., `box-shadow: 0 20px 40px rgba(30, 30, 30, 0.05)`).
- **Glassmorphism:** Reserved exclusively for image-heavy overlays (e.g., property price tags over a photo), using a light blur (8px) to maintain legibility.

## Shapes
The shape language is strictly **Sharp (0px)**. This reinforces the architectural and precision-driven "Luxury meets Technology" theme. 

Sharp corners on buttons, cards, and input fields mimic the clean lines of modern blueprints and high-end cabinetry. Circular shapes are only permitted for purely functional iconography or profile avatars to provide a necessary visual break from the rigid grid.

## Components
- **Buttons:** Primary buttons are charcoal black with white Montserrat uppercase text. They feature no rounding and a subtle color shift to terracotta on hover. Secondary buttons use a 1px charcoal outline.
- **Input Fields:** Minimalist design with only a bottom border (1px) that darkens on focus. Labels should be small, uppercase, and positioned above the line.
- **Cards:** Property cards should be borderless with high-quality imagery spanning the full width. Typography is placed below the image with generous padding.
- **Chips:** Used for property status (e.g., "FOR SALE"). These should be small, sharp rectangles with a light gray background and wide-tracked uppercase text.
- **List Items:** Separated by thin, full-width 1px lines to mimic a ledger or high-end index.
- **Navigation:** A clean, horizontal bar with plenty of whitespace. The active state is indicated by a simple 1px underline or a weight change in the typography.