---
name: Technical Portfolio Framework
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#bcc9cd'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#869397'
  outline-variant: '#3d494c'
  surface-tint: '#4cd7f6'
  primary: '#4cd7f6'
  on-primary: '#003640'
  primary-container: '#06b6d4'
  on-primary-container: '#00424f'
  inverse-primary: '#00687a'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#c0c1ff'
  on-tertiary: '#1000a9'
  tertiary-container: '#9a9dff'
  on-tertiary-container: '#211cb4'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#acedff'
  primary-fixed-dim: '#4cd7f6'
  on-primary-fixed: '#001f26'
  on-primary-fixed-variant: '#004e5c'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#e1e0ff'
  tertiary-fixed-dim: '#c0c1ff'
  on-tertiary-fixed: '#07006c'
  on-tertiary-fixed-variant: '#2f2ebe'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2.5rem
  xl: 4rem
  2xl: 8rem
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is engineered to project a persona of technical mastery, precision, and modern sophistication. It targets high-end engineering recruiters and potential clients who value clean code and architectural integrity. 

The visual style is **Modern Corporate with a Developer Core**. It leverages high-contrast accents against a deep, structured background to mimic the aesthetics of high-end IDEs and cloud infrastructure dashboards. By combining deep slate tones with vibrant neon accents, the UI creates a sense of depth and "light in the dark," symbolizing clarity within complex systems. 

Key attributes include:
- **Precision:** Perfect alignment and consistent mathematical scaling.
- **Luminosity:** Strategic use of cyan and emerald to guide the eye to interactive elements.
- **Technical Sophistication:** Subtle use of monospaced elements to reinforce the developer identity.

## Colors

The color strategy for this design system is built on a "Deep Sea" dark mode palette. 

- **Primary (Cyan):** Used for primary actions, active states, and code highlights. It represents energy and modern technology.
- **Secondary (Emerald):** Used for success states, skill bars, and secondary indicators. It provides a grounded, stable counterpoint to the cyan.
- **Neutral (Slate):** A range of grays with blue undertones that prevent the dark mode from feeling "flat" or "pitch black," maintaining a professional, expensive feel.
- **Backgrounds:** The base uses a near-black navy to reduce eye strain and provide maximum contrast for the accent colors.

## Typography

This design system utilizes a high-tech typographic stack:

1. **Headlines (Geist):** A geometric sans-serif that feels engineered and precise. Used for all major page titles and section headers.
2. **Body (Inter):** The industry standard for readability in digital interfaces. Used for all long-form descriptions and project details.
3. **Labels & Data (JetBrains Mono):** A monospaced font used for metadata, tech stacks, skill percentages, and any UI elements that require a "code" aesthetic.

**Hierarchy Rules:**
- All Spanish text should maintain proper accentuation and character spacing.
- Use `display-lg` sparingly for hero sections only.
- Skill tags and "breadcrumbs" always use `label-sm` in uppercase.

## Layout & Spacing

The layout follows a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

- **Sidebar Admin:** On the dashboard/admin view, a fixed 280px sidebar persists on the left, with the content area expanding fluidly.
- **Project Grid:** Projects are displayed in a 2-column or 3-column layout depending on the screen width.
- **Rhythm:** We use a 4px base unit. Consistent use of `xl` (64px) spacing between major sections (e.g., between "Experience" and "Education") ensures the "generous whitespace" requested.
- **Vertical Centering:** In the Hero section, content is vertically centered with a minimum height of 80vh to create a dramatic entrance.

## Elevation & Depth

Depth is conveyed through **Tonal Layering** and **Subtle Glows** rather than heavy shadows.

- **Level 0 (Background):** The base `#020617` surface.
- **Level 1 (Cards):** Surface color `#1E293B` with a 1px border of `#334155`. This creates a "glass-like" appearance without the heavy blur.
- **Interactive State:** Upon hover, cards should lift slightly using a subtle cyan outer glow (`box-shadow: 0 0 20px rgba(6, 182, 212, 0.15)`) and a border color shift to the primary cyan.
- **Admin Sidebar:** Uses a slightly darker shade than the main content area to establish a clear hierarchy of navigation versus workspace.

## Shapes

The design system uses **Soft (Level 1)** roundedness to maintain a professional, architectural feel. 

- **Small elements (Chips, Tags):** Use `rounded-sm` (4px).
- **Standard elements (Buttons, Inputs, Project Cards):** Use `rounded-md` (8px).
- **Large containers (Modals, Hero sections):** Use `rounded-lg` (12px).

Avoid pill-shaped buttons; rectangular buttons with subtle rounding feel more aligned with a technical portfolio.

## Components

### Buttons
- **Primary:** Solid Cyan (`#06B6D4`) with Slate-900 text. Sharp, high contrast.
- **Secondary:** Ghost style with a Slate-700 border and Cyan text on hover.

### Project Cards
- Elevated cards with a subtle gradient overlay at the bottom to ensure text readability over project screenshots.
- Include a "Tech Stack" row of `label-sm` tags at the bottom of every card.

### Skill Bars
- Background: A dark, recessed track (`#0F172A`).
- Fill: A horizontal linear gradient from Cyan (`#06B6D4`) to Emerald (`#10B981`).
- Labels: JetBrains Mono text placed above the bar, showing the technology name and the percentage.

### Professional Forms
- Input fields use a dark background (`#020617`) with a 1px border.
- Active state: The border changes to Cyan with a 2px "focus ring" glow.
- Labels are always positioned above the input in `label-sm` weight.

### Admin Sidebar
- High-density navigation. Icons are simple 24px line-art.
- Active menu items feature a vertical Cyan bar on the far left of the item to indicate the current location.

### Chips/Tags
- Small, low-contrast containers (`#1E293B`) used to categorize projects (e.g., "React", "Node.js", "TypeScript").