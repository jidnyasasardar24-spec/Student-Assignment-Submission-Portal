---
name: Academic Nexus
colors:
  surface: '#faf8ff'
  surface-dim: '#d9d9e5'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3fe'
  surface-container: '#ededf9'
  surface-container-high: '#e7e7f3'
  surface-container-highest: '#e1e2ed'
  on-surface: '#191b23'
  on-surface-variant: '#434655'
  inverse-surface: '#2e3039'
  inverse-on-surface: '#f0f0fb'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#5c5f61'
  on-secondary: '#ffffff'
  secondary-container: '#e0e3e5'
  on-secondary-container: '#626567'
  tertiary: '#46566c'
  on-tertiary: '#ffffff'
  tertiary-container: '#5e6e85'
  on-tertiary-container: '#e9f0ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#e0e3e5'
  secondary-fixed-dim: '#c4c7c9'
  on-secondary-fixed: '#191c1e'
  on-secondary-fixed-variant: '#444749'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#faf8ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ed'
typography:
  headline-lg:
    fontFamily: Poppins
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Poppins
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
  title-lg:
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 26px
  body-lg:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Poppins
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  margin-safe: 20px
  gutter: 16px
---

## Brand & Style

The design system is engineered for high-stakes academic environments, balancing professional rigor with the accessibility required for daily student use. The personality is organized, encouraging, and dependable, aiming to reduce the cognitive load associated with assignment deadlines and file management.

The aesthetic follows a **Modern Material** approach, blending the structured logic of Google’s design language with **Glassmorphism** and **Tactile** elements to create a sense of depth and focus. The interface prioritizes clarity and status-at-a-glance, ensuring that "Submission Status" and "Due Dates" are the most prominent visual anchors. High-quality whitespace and soft gradients provide a calm, "Zen-like" workspace for students.

## Colors

This color palette utilizes a high-contrast Primary Blue to signify action and authority. 
- **Primary (#2563EB):** Used for main actions, active navigation states, and primary buttons.
- **Surface & Background:** The main canvas is pure White (#FFFFFF), while secondary containers and "glass" backgrounds utilize Light Gray (#F8FAFC) to create subtle separation.
- **Semantic Logic:** Success Green, Warning Orange, and Error Red are reserved strictly for status indicators (e.g., "Submitted," "Late," "Missing").
- **Neutral Grays:** Used for secondary text and borders to maintain a hierarchy that doesn't overwhelm the user.

## Typography

The typography system uses **Poppins** across all levels to maintain a friendly yet professional geometric appearance. 
- **Headlines:** Use SemiBold (600) weights with slightly tighter letter-spacing to create a strong visual "anchor" for page titles.
- **Body Text:** Standardized at 16px for primary reading and 14px for metadata to ensure high legibility on mobile displays.
- **Labels:** Small caps or medium weights are used for categorizing assignments (e.g., "COURSE NAME") to distinguish them from interactive content.

## Layout & Spacing

The design system adheres to an **8pt grid system** (with 4pt increments for fine-tuning). 
- **Margins:** A standard 20px horizontal safe-margin is applied to the main viewport.
- **Vertical Spacing:** Elements are grouped using 16px (md) gaps, while distinct sections (e.g., "Upcoming" vs "Past") are separated by 32px (xl).
- **Mobile Logic:** Designed specifically for a 390x844 resolution, utilizing a single-column layout for assignment lists. Cards should span the full width minus the safe margins.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layers** and **Glassmorphism**:
- **Level 0 (Background):** Pure White (#FFFFFF).
- **Level 1 (Cards):** Soft #F8FAFC surfaces with a 1px stroke (#E2E8F0) and a very soft, diffused shadow (0px 4px 20px rgba(0, 0, 0, 0.05)).
- **Level 2 (Glass Effects):** For floating action buttons or bottom sheets, use a background blur (12px to 20px) with 80% opacity to maintain context of the underlying list.
- **Level 3 (Overlays):** Modals and dialogs use a darker backdrop dim (40% black) to focus the user on the submission task.

## Shapes

The design system uses a consistent **16px (rounded-lg)** corner radius for all primary containers, cards, and modal sheets. 
- **Buttons:** Use 12px roundedness to appear slightly more precise than cards.
- **Input Fields:** Use 8px roundedness to maintain a clean, architectural look.
- **Chips:** Fully pill-shaped (rounded-full) to distinguish status indicators from clickable buttons.

## Components

### Buttons
- **Primary:** Solid #2563EB with white text. 16px height-padding.
- **Secondary:** Transparent background with a #2563EB 1.5px border.
- **Success/Action:** Soft green gradients (Primary Green to a slightly lighter shade) for "Submit" actions to provide a positive psychological cue.

### Cards (The Core Component)
- **Assignment Card:** Features a 16px corner radius, a subtle 1px border, and a "Glass" header for the course name. It includes a progress bar for multi-step submissions.

### Inputs
- **File Drop-zone:** A dashed 2px border (#CBD5E1) with a soft blue tint background (#EFF6FF).
- **Text Fields:** Outlined style with Poppins medium for labels. When focused, the border thickens to 2px in Primary Blue.

### Status Chips
- **Indicators:** Small, pill-shaped tags (e.g., "Graded," "Missing") using high-contrast text on a 15% opacity background of the semantic color (e.g., Red text on light pink background).

### Navigation
- **Bottom Bar:** Clear Material Icons with active states highlighted in Primary Blue. The bar should have a subtle backdrop blur (Glassmorphism) to feel integrated into the OS.