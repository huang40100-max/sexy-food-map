---
name: Ink Coffee Aesthetic
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#4e453d'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#80756c'
  outline-variant: '#d2c4ba'
  surface-tint: '#725a42'
  primary: '#33210d'
  on-primary: '#ffffff'
  primary-container: '#4b3621'
  on-primary-container: '#bd9f83'
  inverse-primary: '#e1c1a4'
  secondary: '#934b00'
  on-secondary: '#ffffff'
  secondary-container: '#fc943b'
  on-secondary-container: '#683300'
  tertiary: '#1d2900'
  on-tertiary: '#ffffff'
  tertiary-container: '#304000'
  on-tertiary-container: '#8ab200'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fedcbe'
  primary-fixed-dim: '#e1c1a4'
  on-primary-fixed: '#291806'
  on-primary-fixed-variant: '#59422c'
  secondary-fixed: '#ffdcc4'
  secondary-fixed-dim: '#ffb781'
  on-secondary-fixed: '#301400'
  on-secondary-fixed-variant: '#703800'
  tertiary-fixed: '#c6f34c'
  tertiary-fixed-dim: '#aad630'
  on-tertiary-fixed: '#151f00'
  on-tertiary-fixed-variant: '#3a4d00'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  h1:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.25'
    letterSpacing: -0.01em
  h3:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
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
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.02em
  caption:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

The design system is anchored in a "Modern Academic" aesthetic—a blend of scholarly focus and the cozy, social atmosphere of a neighborhood cafe. It targets a student demographic that values clarity and speed but appreciates a warm, approachable environment. 

The visual style leans into **Minimalism** with **Tactile** undertones. It prioritizes high legibility and intentional whitespace to reduce cognitive load during a busy school day. The use of soft shadows and generous corner radii creates a "friendly-tech" feel that distinguishes this design system from colder, more corporate restaurant aggregators. The interface should feel like a well-organized digital stationery set: clean, tactile, and inviting.

## Colors

The palette for this design system is inspired by the organic tones of parchment and roasted coffee beans. 

- **Background (Cream/Off-white):** Used for the main canvas to reduce eye strain and provide a softer contrast than pure white.
- **Primary (Coffee/Brown):** Used for all typography, iconography, and structural borders to maintain a grounded, sophisticated look.
- **Action (Orange):** Reserved strictly for high-priority interactions, buttons, and "Open Now" indicators to provide a youthful energy.
- **Success (Light Green):** Used for "Healthy Choice" badges, high ratings, and successful state feedback.

Avoid using pure blacks; instead, use varying opacities of the primary Coffee color to create depth and hierarchy.

## Typography

This design system utilizes **Plus Jakarta Sans** for its entire type scale. This font was chosen for its modern, geometric construction and its friendly, open counters, which resonate with a youthful audience.

Headlines should be set with tight tracking and bold weights to command attention, while body text requires generous line heights to maintain the "spacious" requirement of the brand. For restaurant names in lists, use the `h3` or `body-lg` styles in the primary Coffee color to ensure immediate recognition.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop, centered within the viewport to create a sense of focus and organization. 

- **Grid:** A 12-column grid with 24px gutters.
- **Margins:** Page margins should be a minimum of 24px on mobile and scale to fill the viewport on desktop, keeping the content container at 1200px.
- **Rhythm:** All vertical spacing should be multiples of 8px. Use 48px (xl) between major sections and 16px (md) between elements within a card.
- **Density:** Maintain a low-to-medium density. Elements should have "room to breathe," reflecting the relaxed nature of a cafe environment.

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layers**. This design system avoids harsh borders in favor of soft, diffused shadows that suggest the UI components are resting gently on the cream background.

- **Level 0 (Flat):** Used for the main background.
- **Level 1 (Low):** Default card state. A subtle 4px blur shadow with 5% opacity of the Coffee color.
- **Level 2 (Hover):** When interacting with cards, the shadow should expand to a 12px blur with 10% opacity, and the element should lift slightly (translate -2px) to provide a smooth, tactile response.
- **Surface Contrast:** Use pure white (`#FFFFFF`) for card surfaces to make them "pop" against the cream (`#FDFBF7`) background.

## Shapes

The shape language is defined by significant roundedness to evoke friendliness and safety.

- **Large Components (Cards, Modals):** Use a 16px corner radius.
- **Medium Components (Buttons, Input Fields):** Use a 12px corner radius.
- **Small Components (Chips, Tags):** Use a full pill-radius (100px) for a playful, student-friendly appearance.

Avoid sharp 90-degree angles entirely to maintain the approachable character of the design system.

## Components

- **Buttons:** Primary CTAs use the Orange background with white text. They should have a subtle scale-down effect (0.98x) on click to feel tactile.
- **Cards:** The core of the recommendation system. Cards must include a white background, 16px rounded corners, and a 1px soft Coffee-tinted stroke (5% opacity) to define edges.
- **Chips/Tags:** Use these for cuisine types (e.g., "Noodles," "Cafe"). They should have a light Coffee-colored background with 10% opacity and primary Coffee text.
- **Input Fields:** Search bars should be prominent, featuring a 12px radius and the Cream background to blend slightly into the page, becoming white with a Coffee border on focus.
- **Healthy Indicators:** Utilize the Light Green for "Veggies" or "Organic" labels, using a small leaf icon or a simple circular dot as a status indicator.
- **Hover Transitions:** All hover states for interactive elements must use a 300ms "ease-out" transition for a premium, smooth feel.