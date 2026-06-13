web application/stitch/projects/417535286139052823/screens/2745790897075335115
# Design System Inspired by Under Armour
## 1. Visual Theme & Atmosphere
Under Armour's design system embodies **bold athleticism** blended with **minimalist sophistication**. The palette centers on high-contrast black and white, punctuated by vibrant accent colors that evoke energy and performance. The typography is geometric and strong, reinforcing the brand's positioning as a technical innovator in sportswear. Imagery dominates—full-bleed hero sections showcase athletes in motion, creating a sense of movement and aspiration. The overall aesthetic is modern and direct, avoiding unnecessary ornamentation in favor of clean information architecture and decisive call-to-action pathways. Shadows and depth are minimal, maintaining a flat, contemporary feel that prioritizes clarity and speed.
**Key Characteristics**
- High-contrast monochromatic foundation (near-black `#1D1D1D` against pure white `#FFFFFF`)
- Bold, geometric sans-serif typography (NeuePlakUA family)
- Vibrant accent colors for emphasis and interactive states
- Full-bleed imagery with dark overlays for text legibility
- Minimal shadows; reliance on color and typography for hierarchy
- Performance-oriented, no-nonsense visual language
- Clear, decisive call-to-action buttons with rounded pill shapes
- Generous whitespace supporting readability and breathing room
## 2. Color Palette & Roles
### Primary
- **Brand Dark** (`#1D1D1D`): Primary background color for headers, footers, and dark sections; dominant neutral throughout the interface
- **Brand White** (`#FFFFFF`): Primary text on dark backgrounds; primary background for light sections and cards
### Accent Colors
- **Electric Blue** (`#14A1FF`): Highlight color for hover states, active navigation items, and premium feature badges
- **Sport Red** (`#DC0019`): Error states, urgency indicators, sale badges, and danger alerts
- **Performance Pink** (`#E93E51`): Accent for special promotions and secondary call-to-action elements
- **Forest Green** (`#00834B`): Success states, sustainable product indicators
- **Warm Gold** (`#FFC700`): Warning states, informational alerts, high-value callouts
### Interactive
- **Link Default** (`#14A1FF`): Hyperlinks and interactive text
- **Link Hover** (`#1976D2`): Deepened blue for link hover states
- **Button Primary Dark** (`#1D1D1D`): Solid dark buttons with white text
- **Button Primary Light** (`#FFFFFF`): Solid light buttons with dark text
### Neutral Scale
- **Text Strong** (`#000000`): Maximum contrast text for critical information
- **Text Default** (`#1D1D1D`): Primary body text
- **Text Secondary** (`#5F5F5F`): Subdued text, secondary information, metadata
- **Text Tertiary** (`#949494`): Disabled states, placeholders, helper text
- **Border Subtle** (`#D0D0D0`): Divider lines and subtle borders
### Surface & Borders
- **Surface Light** (`#F7F7F7`): Light background for subtle section differentiation
- **Surface Lighter** (`#F0F0F0`): Slightly darker light surface for cards and containers
- **Border Standard** (`#D0D0D0`): Standard border color for inputs and card edges
- **Border Dark** (`#949494`): More prominent borders when differentiation is needed
## 3. Typography Rules
### Font Family
**Primary:** NeuePlakUA (geometric, technical sans-serif)
- Fallback stack: `NeuePlakUA, -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif`
**Recommended for code:** Monospace (system stack)
- `'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace`
### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|-----------------|-------|
| Display / Hero | NeuePlakUA | 48px | 700 | 64px | 0px | Large hero headlines, page titles |
| Heading 1 | NeuePlakUA | 32px | 700 | 42.66px | 0px | Primary section headings |
| Heading 2 | NeuePlakUA | 24px | 700 | 31.99px | 0px | Secondary section headings, product titles |
| Heading 3 | NeuePlakUA | 16px | 700 | 24px | 0px | Tertiary headings, card titles |
| Heading 6 | NeuePlakUA | 16px | 600 | 24px | 0px | Labels, sub-headings |
| Body Large | NeuePlakUA | 16px | 400 | 24px | 0px | Large body text, expanded product descriptions |
| Body Default | NeuePlakUA | 14px | 400 | 20px | 0px | Standard paragraph text, descriptions |
| Body Small | NeuePlakUA | 12px | 400 | 17.14px | 0px | Secondary text, metadata, captions |
| Button | NeuePlakUA | 12px–14px | 600–700 | 20px | 0px | Interactive button labels (size varies by button type) |
| Link | NeuePlakUA | 14px | 400 | 20px | 0px | Hyperlink text |
| Caption | NeuePlakUA | 12px | 400 | 17.14px | 0px | Fine print, timestamps, helper text |
| Code | Monospace | 12px | 400 | 17.14px | 0px | Technical snippets, inline code |
### Principles
- **Geometric Clarity:** NeuePlakUA's structured letterforms support both headlines and body text, maintaining brand recognition across scales
- **Weight-Based Hierarchy:** Rely on weight shifts (400, 600, 700) rather than excessive size changes; maintains visual cohesion
- **Performance First:** All font sizes are precise px values optimized for readability at various scales; line heights provide generous breathing room
- **Accessibility:** Line heights are 1.4–1.6× font size; no text smaller than 12px on critical paths
- **Technical Polish:** Consistent letter spacing at 0px (trusting the typeface metrics) for clean, modern appearance
## 4. Component Stylings
### Buttons
#### Primary Button (Dark)
- **Background:** `#1D1D1D`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 14px, weight 600
- **Padding:** `0px 16px`
- **Border Radius:** `1440px` (pill shape)
- **Border:** `1px solid #1D1D1D`
- **Line Height:** normal
- **Height:** fit-content
- **Hover State:** Background `#000000`, text `#FFFFFF`
- **Active State:** Background `#0A0A0A`, text `#FFFFFF`
- **Disabled State:** Background `#949494`, text `#D0D0D0`, cursor not-allowed
#### Secondary Button (Light)
- **Background:** `#FFFFFF`
- **Text Color:** `#1D1D1D`
- **Font:** NeuePlakUA, 14px, weight 600
- **Padding:** `0px 16px`
- **Border Radius:** `1440px`
- **Border:** `1px solid #1D1D1D`
- **Line Height:** normal
- **Height:** fit-content
- **Hover State:** Background `#F7F7F7`, text `#1D1D1D`, border `#1D1D1D`
- **Active State:** Background `#E8E8E8`, text `#000000`
- **Disabled State:** Background `#F0F0F0`, text `#949494`, border `#D0D0D0`
#### Ghost Button (Navigation)
- **Background:** transparent (rgba(0, 0, 0, 0))
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 12px, weight 700
- **Padding:** `0px` (no padding; width 100%)
- **Border Radius:** `0px` (no rounding)
- **Border:** none
- **Line Height:** 20px
- **Height:** auto
- **Hover State:** Background rgba(255, 255, 255, 0.1), text `#14A1FF`
- **Active State:** Text `#14A1FF`, underline `2px solid #14A1FF`
- **Disabled State:** Text `#949494`, cursor not-allowed
#### Compact Button (Minimal)
- **Background:** `#1D1D1D`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 12px, weight 700
- **Padding:** `0px` (intrinsic sizing)
- **Border Radius:** `0px` (square, no rounding)
- **Border:** none
- **Line Height:** 20px
- **Height:** 20px
- **Hover State:** Background `#000000`
- **Active State:** Background `#0A0A0A`
### Cards & Containers
#### Product Card
- **Background:** `#FFFFFF`
- **Border:** `1px solid #D0D0D0`
- **Border Radius:** `0px` (sharp corners, per Under Armour's technical aesthetic)
- **Padding:** `16px`
- **Box Shadow:** none (flat design)
- **Hover State:** Border `#1D1D1D`, box-shadow `0px 4px 12px rgba(0, 0, 0, 0.08)`
- **Text Color:** `#1D1D1D` (heading), `#5F5F5F` (body)
- **Image Container:** Full-width, aspect ratio 1:1, background `#F0F0F0`
#### Modal / Dialog
- **Background:** `#1D1D1D`
- **Text Color:** `#FFFFFF`
- **Padding:** `32px`
- **Border Radius:** `12px`
- **Box Shadow:** `0px 8px 32px rgba(0, 0, 0, 0.4)`
- **Border:** none
- **Header Font:** NeuePlakUA, 20px, weight 700
- **Body Font:** NeuePlakUA, 14px, weight 400
- **Close Button:** Icon button, background transparent, color `#FFFFFF`
- **Overlay Background:** rgba(0, 0, 0, 0.6)
#### Hero Section
- **Background:** `#000000` (darkened overlay over full-bleed image)
- **Text Color:** `#FFFFFF`
- **Padding:** `64px 40px`
- **Min Height:** 400px
- **Heading Font:** NeuePlakUA, 48px, weight 700
- **Body Font:** NeuePlakUA, 16px, weight 400
- **CTA Button:** Primary Button variant
### Inputs & Forms
#### Text Input (Default)
- **Background:** rgba(0, 0, 0, 0) (transparent)
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 16px, weight 600
- **Padding:** `0px 24px 0px 0px`
- **Border:** none (underline style via border-bottom)
- **Border Bottom:** `1px solid #949494`
- **Border Radius:** 0px (sharp, angular)
- **Line Height:** 24px
- **Height:** auto
- **Placeholder Color:** `#949494`
- **Focus State:** Border bottom `2px solid #14A1FF`, text color `#FFFFFF`
- **Error State:** Border bottom `2px solid #DC0019`, label color `#DC0019`
- **Disabled State:** Border bottom `1px solid #D0D0D0`, text color `#949494`
#### Checkbox
- **Size:** 16px × 16px
- **Background (Unchecked):** `#FFFFFF`
- **Border:** `1px solid #1D1D1D`
- **Border Radius:** `2px`
- **Checkmark Color:** `#1D1D1D`
- **Background (Checked):** `#1D1D1D`
- **Checkmark Color (Checked):** `#FFFFFF`
- **Focus State:** Box-shadow `0px 0px 0px 2px rgba(20, 161, 255, 0.4)`
#### Radio Button
- **Size:** 16px × 16px
- **Background:** `#FFFFFF`
- **Border:** `2px solid #1D1D1D`
- **Border Radius:** 50%
- **Inner Dot (Selected):** Background `#1D1D1D`, diameter 8px, centered
- **Focus State:** Box-shadow `0px 0px 0px 2px rgba(20, 161, 255, 0.4)`
#### Dropdown / Select
- **Background:** `#FFFFFF`
- **Text Color:** `#1D1D1D`
- **Font:** NeuePlakUA, 14px, weight 400
- **Padding:** `8px 12px`
- **Border:** `1px solid #D0D0D0`
- **Border Radius:** `0px`
- **Arrow Icon:** `#1D1D1D`, right-aligned
- **Hover State:** Border `#1D1D1D`
- **Focus State:** Border `2px solid #14A1FF`, outline none
- **Option Hover:** Background `#F7F7F7`, text `#1D1D1D`
### Navigation
#### Header Navigation (Main)
- **Background:** `#1D1D1D`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 14px, weight 400
- **Padding:** `16px 24px`
- **Border:** none
- **Height:** auto
- **Link Hover State:** Text `#14A1FF`
- **Active Link:** Text `#14A1FF`, underline `2px solid #14A1FF`
- **Separator:** Border right `1px solid #949494`
#### Mobile Navigation (Drawer)
- **Background:** `#F7F7F7`
- **Text Color:** `#1D1D1D`
- **Font:** NeuePlakUA, 14px, weight 400
- **Padding:** `24px`
- **Width:** 420px (max on tablet)
- **Height:** 828px (scrollable)
- **Border:** none
- **Link Hover State:** Background `#E8E8E8`
- **Active Link:** Text `#14A1FF`, background `rgba(20, 161, 255, 0.1)`
- **Close Button:** Ghost button style, positioned top-right
#### Breadcrumb
- **Font:** NeuePlakUA, 12px, weight 400
- **Text Color:** `#5F5F5F` (default), `#1D1D1D` (active)
- **Separator:** `>` character, color `#949494`, margin `0px 8px`
- **Link:** Color `#14A1FF`, hover underline `1px solid #14A1FF`
### Badges
#### Success Badge
- **Background:** `#00834B`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 11px, weight 600
- **Padding:** `4px 8px`
- **Border Radius:** `2px`
#### Error Badge
- **Background:** `#DC0019`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 11px, weight 600
- **Padding:** `4px 8px`
- **Border Radius:** `2px`
#### Warning Badge
- **Background:** `#FFC700`
- **Text Color:** `#1D1D1D`
- **Font:** NeuePlakUA, 11px, weight 600
- **Padding:** `4px 8px`
- **Border Radius:** `2px`
#### Promotion Badge
- **Background:** `#E93E51`
- **Text Color:** `#FFFFFF`
- **Font:** NeuePlakUA, 11px, weight 700
- **Padding:** `6px 12px`
- **Border Radius:** `0px` (sharp, prominent)
### Tabs
#### Tab Button (Active)
- **Background:** transparent
- **Text Color:** `#1D1D1D`
- **Font:** NeuePlakUA, 14px, weight 600
- **Padding:** `12px 16px`
- **Border Bottom:** `2px solid #1D1D1D`
- **Cursor:** pointer
#### Tab Button (Inactive)
- **Background:** transparent
- **Text Color:** `#949494`
- **Font:** NeuePlakUA, 14px, weight 400
- **Padding:** `12px 16px`
- **Border Bottom:** `1px solid transparent`
- **Hover State:** Text `#5F5F5F`
- **Cursor:** pointer
## 5. Layout Principles
### Spacing System
**Base Unit:** 4px
**Scale & Context:**
- **4px:** Micro adjustments, internal padding within tight components
- **8px:** Compact spacing between closely related elements
- **12px:** Gap between form fields, small component clusters
- **16px:** Standard padding for cards and containers; margin between related sections
- **20px:** Gap between component groups
- **24px:** Standard padding for major container sections
- **32px:** Gap between major content blocks
- **40px:** Margin between distinct page sections
- **48px:** Padding around full-width sections; breathing room between chapters
- **56px:** Spacing for premium whitespace between hero and main content
- **60px:** Large section margin on desktop
- **64px:** Hero section padding and major layout rhythm
**Mobile Reduction (at 768px and below):**
- Reduce padding by 25–33%: 64px → 48px, 48px → 32px, 40px → 24px
- Maintain 16px and 24px as baseline mobile padding
### Grid & Container
- **Max Width:** 1440px (full-bleed sections may exceed)
- **Column Strategy:** 12-column fluid grid on desktop; 6-column on tablet; single-column on mobile
- **Gutter:** 16px (space between columns)
- **Container Padding:** 24px on desktop, 16px on tablet, 12px on mobile
- **Section Pattern:**
  - Hero: Full bleed, padding 64px 40px
  - Content sections: Max-width 1440px centered, padding 48px 24px
  - Card grids: 3–4 columns on desktop (gap 20px), 2 columns on tablet, 1 on mobile
  - Footer: Max-width 1440px, padding 60px 24px
### Whitespace Philosophy
Under Armour's layout emphasizes **generous negative space** to ensure readability and focus. Large sections of whitespace (48px–64px) separate distinct content regions, allowing the eye to rest and process information. Within cards and components, internal spacing (16px–24px) creates breathing room between text and edges. On mobile, whitespace is reduced proportionally but never eliminated; even at 12px padding, the hierarchy remains clear. Full-bleed hero imagery is left uncluttered; text overlays use high contrast and are sparingly deployed. The philosophy is: *every pixel of whitespace earns its place through improved clarity and focus.*
### Border Radius Scale
- **0px:** Most cards, containers, and buttons (sharp, technical aesthetic)
- **2px:** Checkboxes, small badges, subtle form elements
- **4px:** Rarely used; transitional radius for soft cards only when needed
- **12px:** Modal dialogs, floating panels, expanded menus
- **1440px:** Pill-shaped buttons, rounded call-to-action elements (full radius for compact pills)
- **50%:** Radio buttons, circular avatars, badge pins
## 6. Depth & Elevation
| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (0) | No shadow, flat background | Default cards, sections, standard UI |
| Hover (+1) | `0px 4px 12px rgba(0, 0, 0, 0.08)` | Card hover states, elevated buttons |
| Elevated (+2) | `0px 8px 24px rgba(0, 0, 0, 0.12)` | Tooltips, dropdowns, secondary floating content |
| Modal (+3) | `0px 8px 32px rgba(0, 0, 0, 0.4)` | Modals, dialogs, full-screen overlays |
| Maximum (+4) | `0px 12px 40px rgba(0, 0, 0, 0.16)` | Floating action buttons, sticky headers on scroll |
**Shadow Philosophy:**
Under Armour's elevation system prioritizes **minimal shadow usage**, maintaining a flat, modern aesthetic. Shadows are introduced sparingly—primarily on hover states (to indicate interactivity) and modals (to establish hierarchy). The shadow colors use transparent black (rgba(0, 0, 0, ...)) to ensure consistency against all backgrounds. On dark backgrounds, shadow opacity is increased slightly to maintain clarity. The philosophy is **clarity through restraint**: shadows appear only when they provide functional feedback (interactivity) or establish a modal context (focus), never for pure aesthetics.
## 7. Do's and Don'ts
### Do
- **Use bold, high-contrast text** against backgrounds; maintain a minimum 7:1 contrast ratio for accessibility
- **Lean on weight shifts** (400, 600, 700) in typography rather than excessive size changes for hierarchy
- **Embrace negative space** between sections; sections should feel distinct and breathable, not crowded
- **Deploy accent colors strategically** (Electric Blue `#14A1FF` for interactive feedback, Sport Red `#DC0019` for error/alert states)
- **Keep borders sharp and angular** (0px radius) for cards and containers to maintain the technical, athletic brand feel
- **Use full-bleed hero imagery** with dark overlays and centered text for impact and storytelling
- **Implement pill-shaped buttons** (`1440px` border radius) for primary CTAs; they feel modern and approachable
- **Apply shadows only on hover or modals** to signal interactivity and hierarchy without cluttering the interface
- **Size interactive elements at 16px (44px min height) on mobile** to ensure comfortable touch targets
- **Test all colors for color-blind accessibility** (use tools to verify red/green differentiation)
### Don't
- **Don't use soft, blurred shadows** for casual depth; rely on color and typography instead
- **Don't apply multiple accent colors to a single component** (e.g., a button shouldn't be both blue and red)
- **Don't exceed 18px font size for body text**; it creates illegibility and looks unprofessional
- **Don't overuse italic or script typefaces**; stick to NeuePlakUA for brand consistency
- **Don't mix rounded (12px) and sharp (0px) radii on adjacent cards**; establish a clear visual language
- **Don't place text directly on uncontrolled image backgrounds** without a scrim (dark overlay) for legibility
- **Don't use disabled state styling (`#949494` text) for anything other than truly disabled controls**
- **Don't add padding below 16px on desktop or 12px on mobile** for major content sections; it feels cramped
- **Don't layer multiple shadows**; pick one elevation level and commit
- **Don't assume brand colors alone convey meaning** (red ≠ error); use icons, text labels, and placement to reinforce semantics
- **Don't set line heights below 1.4× font size**; reading becomes difficult
## 8. Responsive Behavior
### Breakpoints
| Breakpoint | Width | Key Changes |
|------------|-------|-------------|
| Mobile | 320px–767px | Single column, 12px padding, 16px base spacing, large touch targets (44px), stacked navigation |
| Tablet | 768px–1023px | 2 columns (or 6-col grid), 16px padding, 24px spacing, adjusted font sizes (-2px headlines), drawer menu |
| Desktop | 1024px–1440px | 3–4 columns (or 12-col grid), 24px padding, full 64px spacing, horizontal navigation, side panels |
| Large Desktop | 1440px+ | Max-width container (1440px) centered, full feature set, expanded layouts |
### Touch Targets
- **Minimum height:** 44px (iOS guideline) for all interactive elements on mobile and tablet
- **Minimum width:** 44px for buttons, icon buttons, and radio buttons
- **Recommended spacing between targets:** 8px minimum, 12px optimal to avoid accidental taps
- **Text links on mobile:** Wrap in a 44px min-height container if text alone is smaller
- **Hover states:** Desktop only; do not apply on touch devices (use active/focus states instead)
### Collapsing Strategy
**Typography:**
- Heading 1: 32px (desktop) → 24px (tablet) → 20px (mobile)
- Heading 2: 24px → 18px → 16px
- Body: 16px → 14px → 14px
- Button: 14px → 12px → 12px (maintain readability)
**Spacing:**
- Section padding: 64px (desktop) → 48px (tablet) → 32px (mobile)
- Gap between cards: 20px → 16px → 12px
- Container padding: 24px → 16px → 12px
**Layout:**
- Hero section: Full-bleed on all sizes; padding reduces on mobile (64px → 32px)
- Card grid: 4 columns (desktop) → 2 columns (tablet) → 1 column (mobile)
- Navigation: Horizontal menu → drawer (at 768px)
- Modals: Full-width container on mobile (minus 12px margin), centered on desktop
**Images:**
- Aspect ratios remain constant (1:1, 16:9) across all breakpoints
- Image sizes reduce with container width; use CSS `max-width: 100%` and `height: auto`
- Full-bleed hero: Maintain min-height 300px on mobile, 400px on tablet, 500px on desktop
## 9. Agent Prompt Guide
### Quick Color Reference
- **Primary CTA Button:** Brand Dark (`#1D1D1D`) background with white text
- **Secondary CTA Button:** White (`#FFFFFF`) background with dark text
- **Interactive Elements (Links, Hover):** Electric Blue (`#14A1FF`)
- **Error / Alert / Danger:** Sport Red (`#DC0019`)
- **Success / Positive:** Forest Green (`#00834B`)
- **Warning / Caution:** Warm Gold (`#FFC700`)
- **Background (Dark Sections):** Brand Dark (`#1D1D1D`)
- **Background (Light Sections):** White (`#FFFFFF`)
- **Surface / Card:** White (`#FFFFFF`) with optional border `1px solid #D0D0D0`
- **Text (Heading):** Brand Dark (`#1D1D1D`)
- **Text (Body):** Brand Dark (`#1D1D1D`)
- **Text (Secondary):** Secondary Gray (`#5F5F5F`)
- **Text (Tertiary / Disabled):** Tertiary Gray (`#949494`)
- **Border / Divider:** Border Subtle (`#D0D0D0`)
- **Modal Background:** Brand Dark (`#1D1D1D`)
- **Modal Text:** White (`#FFFFFF`)
- **Overlay (Image Scrim):** rgba(0, 0, 0, 0.6)
### Iteration Guide
1. **Start with a dark background section (`#1D1D1D`)** for headers, footers, and hero regions; use white text (`#FFFFFF`) for maximum contrast and athletic energy.
2. **Use NeuePlakUA exclusively** for all interface text; the geometric letterforms reinforce brand identity and technical sophistication.
3. **Apply pill-shaped buttons** (`border-radius: 1440px`) for all primary call-to-action elements; use rounded corners sparingly elsewhere (modals at `12px`, everything else at `0px`).
4. **Reserve Electric Blue (`#14A1FF`)** for interactive feedback only—links, hover states, active navigation, and secondary highlights; do not use for primary buttons or containers.
5. **Deploy Sport Red (`#DC0019`)** strictly for error states, alerts, and danger indicators; never use for positive actions or information.
6. **Enforce high contrast**: Primary text against dark backgrounds must be white (`#FFFFFF`); primary text against light backgrounds must be near-black (`#1D1D1D`); minimum 7:1 contrast ratio.
7. **Space sections generously**: Use 48px–64px margin between distinct content blocks on desktop; reduce proportionally on mobile (32px–48px); never compress to less than 24px.
8. **Keep cards flat**: Apply `border-radius: 0px` and `box-shadow: none` by default; only add `box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.08)` on hover to signal interactivity.
9. **Mobile-first typography**: Headlines at 16px on mobile scale to 24px on desktop; body text stays at 14px–16px; button text at 12px–14px; ensure 44px minimum touch target height.
10. **Use borders strategically**: Light borders (`#D0D0D0`) separate subtle card sections; dark borders (`#1D1D1D`) establish clear container boundaries; never stack multiple border styles on one element.
11. **Leverage the spacing scale** (4px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 56px, 60px, 64px) for consistency; avoid arbitrary spacing values.
12. **Implement dark overlays** (rgba(0, 0, 0, 0.6)) over full-bleed hero imagery to ensure text legibility; never place white or light text directly on uncontrolled images.