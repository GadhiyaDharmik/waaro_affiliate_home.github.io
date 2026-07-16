---
name: Luminous Precision
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#4f4632'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#827660'
  outline-variant: '#d4c5ab'
  surface-tint: '#ffc817'
  primary: '#ffc817'
  on-primary: '#ffffff'
  primary-container: '#ffc107'
  on-primary-container: '#6d5100'
  inverse-primary: '#fabd00'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#555f6d'
  on-tertiary: '#ffffff'
  tertiary-container: '#c1cbdc'
  on-tertiary-container: '#4c5664'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdf9e'
  primary-fixed-dim: '#fabd00'
  on-primary-fixed: '#261a00'
  on-primary-fixed-variant: '#5b4300'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#d9e3f4'
  tertiary-fixed-dim: '#bdc7d8'
  on-tertiary-fixed: '#121c28'
  on-tertiary-fixed-variant: '#3e4755'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Geist
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.03em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  mono-code:
    fontFamily: geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  stack-xl: 64px
---

## Brand & Style
The design system is engineered for a premium SaaS experience that balances high-utility performance with an editorial aesthetic. It targets sophisticated professional users who value clarity and efficiency. 

The visual style is a hybrid of **Minimalism** and **Glassmorphism**, heavily influenced by the "Linear" aesthetic. It emphasizes structural integrity through generous whitespace, precise alignment, and subtle depth. The emotional response is one of confidence and calm—achieved through a "soft-tech" approach where sharp data meets smooth, organic surfaces. Surfaces utilize micro-textures and soft background blurs to create a sense of layered physical space without the clutter of traditional skeuomorphism.

## Colors
The palette is anchored by a high-chroma **Deep Yellow** used sparingly for primary actions and critical highlights. This is balanced against a sophisticated grayscale ramp ranging from "Slate 950" to "White."

In light mode, the primary background is pure white to maximize breathing room, while surfaces use a subtle cool-gray tint to define container boundaries. In dark mode, we transition to a "Deep Onyx" to maintain the premium feel, avoiding pure blacks to prevent eye strain and preserve shadow visibility. Gradients should be used with extreme restraint—only as a subtle 5% opacity overlay on primary buttons or as a decorative background mesh behind glass components.

## Typography
The typographic system utilizes **Geist** for headings and UI labels to provide a technical, precise character, while **Inter** is used for body copy to ensure maximum legibility at smaller scales. 

The hierarchy relies on tight tracking (letter-spacing) for large display sizes to create a "compact" premium look. For body text, the line height is generous (1.5x - 1.6x) to facilitate reading of long-form data. Weight distribution is purposeful: use SemiBold (600) for section headers and Medium (500) for interactive labels to distinguish them from standard content.

## Layout & Spacing
The design system employs a **12-column fluid grid** for desktop, transitioning to a **4-column grid** for mobile. A strict 8px base unit (the "Step") governs all padding and margins to ensure mathematical harmony.

Layouts should favor high-density content blocks separated by wide "rivers" of white space (32px or 64px) to prevent visual overwhelm. Components within a card should follow the `stack-sm` or `stack-md` increments. Sidebars are fixed-width (240px) with a semi-transparent blur effect when overlaid on mobile, while the main content area remains flexible.

## Elevation & Depth
Depth is communicated through **Ambient Shadows** and **Backdrop Blurs** rather than heavy borders. 

- **Level 0 (Floor):** Pure background color.
- **Level 1 (Cards):** Subsurface with a 1px border (#E5E7EB) and a soft, wide shadow: `0 4px 20px -2px rgba(0,0,0,0.05)`.
- **Level 2 (Popovers/Modals):** Elevated surfaces using a 12px background blur and 60% opacity fill, with a more pronounced shadow: `0 12px 40px -4px rgba(0,0,0,0.1)`.

Interactions like hover should cause an element to "lift" slightly (transitioning from Level 1 to a slightly darker border and larger shadow).

## Shapes
The shape language is defined by the **16px radius (rounded-lg)** for all primary containers and cards. This large radius creates a friendly, approachable frame for the otherwise technical content.

Smaller elements like buttons and input fields use a **8px radius (rounded-md)** to maintain a structured look, while "Chips" and tags utilize a full **Pill** shape. Consistency in corner smoothing is vital; ensure that nested elements have a smaller radius than their parent to maintain visual concentricity.

## Components

### Buttons
- **Primary:** Deep Yellow (#FFC107) background with Slate 950 text. High contrast is mandatory. Use a subtle inner-glow top border (1px white at 20% opacity) for a tactile feel.
- **Secondary:** Transparent background with a 1px Slate 200 border. On hover, apply a 5% slate fill.
- **Ghost:** No border or background. Used for utility actions within tables.

### Cards
Cards are the primary organizational unit. They must feature a 1px solid border (#E5E7EB) and 24px internal padding. For premium "Feature" cards, use a subtle radial gradient highlight in the top-left corner (primary yellow at 5% opacity).

### Form Inputs
Inputs use a white background with a 1px border. On focus, the border transitions to the primary yellow with a 4px "glow" (shadow) of the same color at 15% opacity. Labels are always `label-sm` and positioned above the field.

### Data Tables
Tables should be borderless on the sides. Rows are separated by 1px light gray lines. Header cells use `label-sm` with a light-gray text color and 10% tracking. Alternate row striping is discouraged; instead, use a subtle hover state on the entire row to maintain a clean "infinite" look.

### Chips & Badges
Small, pill-shaped indicators. Use a low-saturation version of the status color (e.g., light green for "Success") with high-saturation text to ensure legibility without being distracting.