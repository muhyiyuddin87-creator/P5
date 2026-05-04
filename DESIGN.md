---
name: Organic Steep
colors:
  surface: '#f8faf5'
  surface-dim: '#d9dbd6'
  surface-bright: '#f8faf5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4ef'
  surface-container: '#edeeea'
  surface-container-high: '#e7e9e4'
  surface-container-highest: '#e1e3de'
  on-surface: '#191c1a'
  on-surface-variant: '#434840'
  inverse-surface: '#2e312e'
  inverse-on-surface: '#f0f1ec'
  outline: '#73796f'
  outline-variant: '#c3c8bd'
  surface-tint: '#496640'
  primary: '#334f2b'
  on-primary: '#ffffff'
  primary-container: '#4a6741'
  on-primary-container: '#c2e4b4'
  inverse-primary: '#afd0a1'
  secondary: '#895200'
  on-secondary: '#ffffff'
  secondary-container: '#feb158'
  on-secondary-container: '#734400'
  tertiary: '#494843'
  on-tertiary: '#ffffff'
  tertiary-container: '#61605b'
  on-tertiary-container: '#dddad4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#caecbc'
  primary-fixed-dim: '#afd0a1'
  on-primary-fixed: '#062104'
  on-primary-fixed-variant: '#324e2a'
  secondary-fixed: '#ffdcbc'
  secondary-fixed-dim: '#ffb86a'
  on-secondary-fixed: '#2c1700'
  on-secondary-fixed-variant: '#683d00'
  tertiary-fixed: '#e5e2db'
  tertiary-fixed-dim: '#c9c6c0'
  on-tertiary-fixed: '#1c1c18'
  on-tertiary-fixed-variant: '#474742'
  background: '#f8faf5'
  on-background: '#191c1a'
  surface-variant: '#e1e3de'
typography:
  h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Noto Serif
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Noto Serif
    fontSize: 28px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style
The brand personality of this design system is serene, artisanal, and rejuvenating. It targets a mindful audience that values wellness, craftsmanship, and the sensory ritual of tea drinking. The emotional response is one of "calm clarity"—a digital sanctuary that feels as refreshing as the first sip of a premium brew.

The design style is a blend of **Minimalism** and **Tactile Modernism**. It prioritizes generous whitespace to evoke a sense of purity and breathability, while using organic shapes and subtle depth to prevent the UI from feeling clinical. The aesthetic focuses on high-quality photography and intentional typographic hierarchy to mirror the premium nature of the products.

## Colors
This design system utilizes a palette inspired by the botanical lifecycle of tea. 

- **Primary (Tea Green):** A deep, muted leaf green used for core branding, primary buttons, and active states. It represents growth and natural authenticity.
- **Secondary (Honey Amber):** A warm, golden hue used for accents, highlights, and secondary calls to action. It mimics the glow of steeped tea and honey.
- **Tertiary (Clean White/Cream):** A soft, off-white base color that provides a warmer, more organic foundation than pure digital white.
- **Neutral (Charcoal):** A soft black with a hint of green-grey used for primary text and iconography to maintain readability without harsh contrast.

## Typography
The typographic pairing is designed to balance tradition with modern accessibility. 

**Noto Serif** is used for headlines to convey a sense of heritage, quality, and editorial elegance. It should be used for all H1 through H3 tags to anchor the page layout.

**Plus Jakarta Sans** is used for body copy and interface labels. Its soft, rounded terminals complement the organic theme of the brand while ensuring high legibility on mobile and desktop screens. 

- Use **body-lg** for product descriptions and introductory paragraphs.
- Use **label-sm** for category tags and small navigation elements, applying a slight letter spacing for a premium feel.

## Layout & Spacing
This design system utilizes a **Fixed Grid** system for desktop and a **Fluid Grid** for mobile. 

The layout relies on a 12-column grid for desktop with wide margins to create a focused, premium reading experience. The spacing rhythm follows an 8px base unit. 

- **Section Gaps:** Use large vertical spacing (80px+) between major homepage sections to reinforce the minimal, airy aesthetic.
- **Content Stacking:** Use 16px (stack-md) for internal element spacing within cards and 32px (stack-lg) between headline and body groupings.

## Elevation & Depth
Depth is communicated through **Ambient Shadows** and **Tonal Layers**. 

The design avoids harsh dropshadows. Instead, it uses ultra-diffused shadows with a slight color tint derived from the primary green (#4A6741 at 5-8% opacity). Surfaces should feel "lifted" rather than "floating."

- **Level 0 (Surface):** The Tertiary Cream background.
- **Level 1 (Cards):** Clean white surfaces with a soft, wide-blur shadow (Y: 4px, Blur: 20px).
- **Level 2 (Active/Hover):** Increased shadow depth and a subtle 1px border in a lighter shade of green to indicate interactivity.

## Shapes
The shape language is defined by **Soft Roundedness**. This echoes the natural curves of tea leaves and ceramic vessels.

- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) corner radius.
- **Large Elements:** Featured product sections and image containers use a 1.5rem (24px) corner radius.
- **Iconography:** Icons should feature rounded caps and corners; avoid sharp terminals.

## Components
- **Buttons:** Primary buttons are solid Tea Green with white text and 16px vertical padding. Secondary buttons use a Tea Green ghost style (outline) or Honey Amber for high-conversion actions like "Checkout."
- **Input Fields:** Use a subtle off-white fill with a 1px border in a light neutral. On focus, the border transitions to Tea Green. Labels are always placed above the field in **label-sm**.
- **Cards:** Product cards use a white background with a subtle shadow. Images should have a soft 12px radius. Titles are centered or left-aligned using the Serif font.
- **Chips/Tags:** Used for tea types (e.g., "Oolong," "Herbal"). These are pill-shaped with a light tint of the Primary Green and dark green text.
- **Progress Indicators:** For the checkout or brewing guides, use thin, elegant lines in Honey Amber.
- **Stepping/Quantity Selectors:** Soft-rounded containers with icon-based plus/minus buttons to facilitate a tactile shopping experience.