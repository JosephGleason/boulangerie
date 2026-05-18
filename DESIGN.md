# Boulangerie Bistro & Cafe - Design System

## Color Strategy: Committed
One saturated warm tone carries 30-60% of the surface, grounded by tinted neutrals.

### Palette (OKLCH)
- **Surface**: oklch(0.97 0.008 75) - warm cream, tinted toward baked wheat
- **Surface Elevated**: oklch(0.99 0.005 75) - near-white with warmth
- **Text Primary**: oklch(0.18 0.012 55) - deep espresso brown, never pure black
- **Text Secondary**: oklch(0.45 0.015 55) - muted warm brown
- **Text Tertiary**: oklch(0.58 0.010 55) - lighter warm gray
- **Accent**: oklch(0.42 0.08 30) - deep terracotta/burnt sienna
- **Accent Light**: oklch(0.88 0.04 30) - soft terracotta wash
- **Border**: oklch(0.88 0.012 55) - warm stone line
- **Border Subtle**: oklch(0.92 0.008 55) - barely-there divider

### Semantic
- **Interactive**: accent color
- **Interactive Hover**: oklch(0.36 0.09 30) - deepened accent
- **Success**: oklch(0.55 0.12 145) - muted sage green
- **Error**: oklch(0.50 0.15 25) - deep wine red

## Typography

### Font Stack
- **Display**: "Darker Grotesque", sans-serif - thin, high-contrast Parisian grotesque for headers
- **Body**: "Figtree", system-ui, sans-serif - warm humanist sans for menus, descriptions, navigation
- **Accent**: "EB Garamond", Georgia, serif - italic for prices, quotes, special callouts

### Scale (clamp-based fluid)
- **Display XL**: clamp(3rem, 5vw + 1rem, 5.5rem) / weight 400 / tracking -0.03em
- **Display**: clamp(2.25rem, 4vw + 0.5rem, 3.5rem) / weight 400 / tracking -0.02em
- **Heading**: clamp(1.5rem, 2.5vw + 0.5rem, 2rem) / weight 500 / tracking -0.01em
- **Subheading**: 1.125rem / weight 600 / tracking 0.08em / uppercase
- **Body**: 1rem / weight 400 / leading 1.7
- **Caption**: 0.8125rem / weight 500 / tracking 0.04em
- **Price**: "Cormorant Garamond" 1.125rem / weight 500 / italic

### Line Length
- Body text max: 65ch
- Menu descriptions max: 55ch

## Elevation
- **Level 0**: No shadow (default surface)
- **Level 1**: 0 1px 3px oklch(0.18 0.012 55 / 0.04) - subtle lift for cards
- **Level 2**: 0 8px 24px oklch(0.18 0.012 55 / 0.06) - floating nav, modals
- **Level 3**: 0 16px 48px oklch(0.18 0.012 55 / 0.08) - hero overlays

## Spacing
- **Section gap**: clamp(6rem, 10vw, 10rem)
- **Component gap**: 2rem - 3rem
- **Text block gap**: 1rem - 1.5rem
- **Inline gap**: 0.5rem - 1rem

## Layout
- **Max content width**: 1280px
- **Menu grid**: asymmetric 2-column on desktop, single column mobile
- **Section rhythm**: alternate between full-bleed and contained

## Motion
- **Page enter**: translateY(24px) + opacity 0 -> 0, duration 800ms, ease-out-expo
- **Hover**: scale(1.02) on cards, duration 400ms, cubic-bezier(0.32, 0.72, 0, 1)
- **Nav scroll**: backdrop-blur transition on scroll, duration 300ms
- **Stagger**: 80ms between sibling items on scroll-reveal

## Components
- **Menu Item**: Name left-aligned, dotted leader, price right-aligned. Description below in secondary text.
- **Section Divider**: thin 1px warm stone line, 3rem margin each side
- **Navigation**: Floating pill, warm cream glass with blur on scroll
- **CTA**: Terracotta fill, warm cream text, rounded-full, generous padding

## Photography Direction
- Warm natural light, shallow depth of field
- Overhead and 45-degree angles on dishes
- Linen textures, raw wood surfaces, ceramic plates
- No styled/stock photography aesthetic
