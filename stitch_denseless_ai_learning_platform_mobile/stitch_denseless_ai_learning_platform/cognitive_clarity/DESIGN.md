---
name: Cognitive Clarity
colors:
  surface: '#fdf8ff'
  surface-dim: '#ddd8e0'
  surface-bright: '#fdf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f2fa'
  surface-container: '#f1ecf4'
  surface-container-high: '#ebe6ee'
  surface-container-highest: '#e6e1e9'
  on-surface: '#1c1b20'
  on-surface-variant: '#494551'
  inverse-surface: '#312f35'
  inverse-on-surface: '#f4eff7'
  outline: '#7a7582'
  outline-variant: '#cbc4d2'
  surface-tint: '#6750a4'
  primary: '#4f388a'
  on-primary: '#ffffff'
  primary-container: '#6750a4'
  on-primary-container: '#e0d2ff'
  inverse-primary: '#cfbdff'
  secondary: '#63597c'
  on-secondary: '#ffffff'
  secondary-container: '#e0d4fd'
  on-secondary-container: '#635a7c'
  tertiary: '#765b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#c9a74d'
  on-tertiary-container: '#503d00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#cfbdff'
  on-primary-fixed: '#22005d'
  on-primary-fixed-variant: '#4e378a'
  secondary-fixed: '#e8ddff'
  secondary-fixed-dim: '#cdc0e8'
  on-secondary-fixed: '#1e1635'
  on-secondary-fixed-variant: '#4a4263'
  tertiary-fixed: '#ffdf93'
  tertiary-fixed-dim: '#e7c365'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#594400'
  background: '#fdf8ff'
  on-background: '#1c1b20'
  surface-variant: '#e6e1e9'
typography:
  h1:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Roboto
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Roboto
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-sm:
    fontFamily: Roboto
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: Nunito
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin: 40px
---

## Brand & Style
The design system focuses on "Cognitive Clarity"—a philosophy that minimizes interface friction to maximize focus. The brand persona is that of a high-functioning academic assistant: it is precise, quiet when not needed, and authoritative when providing insights. 

The visual style is a hybrid of **Corporate Modern** and **Minimalism**. It utilizes a strict structural grid to organize complex AI-driven data, while maintaining a lightweight feel through generous whitespace and a restricted color palette. The intent is to evoke a sense of calm and order, reducing the "information density" typical of study platforms to prevent student burnout.

## Colors
This design system employs a high-contrast palette optimized for long-duration reading, specifically tailored for a **Light Mode** experience to provide a crisp, paper-like clarity for daytime study sessions.

In this light-themed environment, the primary purple tones are professional and academic, offering strong legibility against clean, light surfaces. Tertiary accents in gold provide warm highlights for achievements or high-value insights, while the neutral palette ensures that the background architecture remains unobtrusive. Surface colors use subtle tonal shifts rather than heavy shadows to distinguish layers, maintaining a flat, modern aesthetic that feels organized and airy.

## Typography
The design system utilizes a multi-font approach to maximize readability and structural distinction. **Inter** is reserved for headlines to maintain a precise, modern appearance. **Roboto** is employed for all body text, offering a neutral and familiar reading experience that excels in long-form educational content. **Nunito** is used for labels and metadata, providing a soft, approachable, and highly legible character for secondary information.

Headlines are tight and bold to provide immediate context, while body text uses a generous 1.6 line height to facilitate effortless reading of long-form study materials. To differentiate metadata from content, use the `label-caps` style for tags, categories, and small utility text.

## Layout & Spacing
This design system uses a **fixed-grid** model for desktop, centered within the viewport. A 12-column grid provides the necessary structure for complex dashboard layouts and split-screen study views (e.g., notes on one side, AI chat on the other).

The spacing rhythm is based on a 4px/8px incremental scale. Use `lg` and `xl` spacing for major section breaks to prevent the interface from feeling cluttered. For internal component layout, stick to `xs` and `sm` to keep related information tightly grouped.

## Elevation & Depth
To maintain the minimalist aesthetic in a light environment, depth is communicated through **Tonal Layers** and **Low-contrast outlines** to keep the interface feeling light and accessible.

- **Level 0 (Background):** Purest light surface (Background color).
- **Level 1 (Cards/Containers):** A subtle 1px border using the system `outline-variant` color. No shadow.
- **Level 2 (Active/Hover):** A soft, extra-diffused ambient shadow to indicate interactivity, using a subtle grey-tinted glow.
- **Level 3 (Modals/Popovers):** Use a slightly heavier shadow and a semi-transparent backdrop blur (12px) to focus the user's attention.

## Shapes
The design system adopts a **Soft** shape language. This slight rounding (0.25rem - 0.75rem) removes the "aggression" of sharp corners found in traditional academic software, making the platform feel more modern and approachable. 

Use the base `rounded` for buttons and inputs, and `rounded-lg` for large cards and primary containers. This consistency reinforces the structured, organized nature of the platform.

## Components

- **Buttons:** Primary buttons use a solid fill of the primary color with high-contrast text. Secondary buttons use a ghost style (1px border) to maintain hierarchy.
- **Input Fields:** Use a subtle background fill (`surface` color) with a 1px bottom border that transitions to a full primary border on focus.
- **Cards:** Clean containers with `sm` padding and a 1px border. Avoid shadows unless the card is being dragged or hovered.
- **Chips/Tags:** Used for academic subjects or AI keywords. These should have a light tint of the primary color and no border.
- **Study Sidebar:** A vertical navigation component on the left, using a distinct `surface-container` color to separate it from the main content area.
- **AI Response Block:** A distinct container with a slightly different background hue or a subtle left-accent border in the tertiary gold color to signify machine-generated content.
- **Progress Bars:** Thin, 4px height bars using the primary color to track study goals without distracting from the text.