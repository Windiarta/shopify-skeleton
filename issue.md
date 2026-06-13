# Redesign Shopify Theme to Sportswear E-commerce Catalog (Performance Elite)

This guide provides a detailed, step-by-step instruction set for a junior developer to implement the Under Armour-inspired **Sportswear E-commerce Catalog** ("Performance Elite / Velocity") design system. It also includes instructions on how to show the remaining stock (sisa stok) of variants on the product detail page.

---

## 1. Design System Specifications (Under Armour Vibe)

*   **Typography**:
    *   **Headings**: `Archivo Narrow`, sans-serif (Bold, uppercase, sometimes italic/tracking-tighter).
    *   **Body Text**: `Inter`, sans-serif.
*   **Colors**:
    *   `Brand Dark` (`#1D1D1D`): Main neutral, used for headers, footers, dark backgrounds.
    *   `Brand White` (`#FFFFFF`): Surfaces, body backgrounds.
    *   `Electric Blue` (`#14A1FF`): Primary interactive feedback (hover states, link default).
    *   `Sport Red` (`#DC0019`): Urgency, sales, error states.
    *   `Surface Light` (`#F7F7F7`) & `Surface Lighter` (`#F0F0F0`): Card/container backgrounds.
    *   `Border Subtle` (`#D0D0D0`): Dividers and light card borders.
*   **Border Radius**:
    *   `0px` (Flat/Sharp): Product cards, input fields, images.
    *   `1440px` (Pill): Primary and secondary buttons.
*   **Micro-interactions**:
    *   Product image zoom on card hover.
    *   Pill buttons glow and lift on hover.
    *   Megamenu navigation links underline animation.

---

## 2. Step-by-Step Implementation Guide

### Step 1: Update Tailwind v4 Theme Variables
**File to modify:** `frontend/styles/theme.css`

Replace the `@theme` block with the new Sportswear Catalog variables. This will set your global colors and fonts:

```css
@theme {
  --color-primary: #1d1d1d;          /* Brand Dark */
  --color-contrast: #ffffff;         /* Brand White */
  --color-notice: #DC0019;           /* Sport Red */
  --color-shop-pay: #5a31f4;

  /* Sportswear Custom Palette */
  --color-sport-red: #DC0019;
  --color-electric-blue: #14A1FF;
  --color-performance-pink: #E93E51;
  --color-forest-green: #00834B;
  --color-warm-gold: #FFC700;
  --color-surface-light: #F7F7F7;
  --color-surface-lighter: #F0F0F0;
  --color-text-secondary: #5F5F5F;
  --color-text-tertiary: #949494;
  --color-border-subtle: #D0D0D0;

  --spacing-nav: var(--height-nav);
  --spacing-screen-no-nav: calc(
    var(--screen-height, 100vh) - var(--height-nav)
  );
  --spacing-mobileGallery: calc(100vw - 3rem);
  --spacing-prose-narrow: 45ch;
  --spacing-prose-wide: 80ch;

  /* Set Font Stacks */
  --font-body: 'Inter', sans-serif;
  --font-heading: 'Archivo Narrow', sans-serif;

  --text-display: var(--font-size-display);
  --text-display-line-height: 1.1;
  --text-heading: var(--font-size-heading);
  --text-heading-line-height: 1.25;
  --text-lead: var(--font-size-lead);
  --text-lead-line-height: 1.333;
  --text-copy: var(--font-size-copy);
  --text-copy-line-height: 1.5;
  --text-fine: var(--font-size-fine);
  --text-fine-line-height: 1.333;

  --font-weight-body-weight: 400;
  --font-weight-body-weight-bold: 600;
  --font-weight-heading-weight: 700;

  --shadow-border: inset 0px 0px 0px 1px rgb(var(--color-primary) / 0.08);
  --shadow-dark-header: inset 0px -1px 0px 0px rgba(21, 21, 21, 0.4);
  --shadow-light-header: inset 0px -1px 0px 0px rgba(21, 21, 21, 0.05);
}
```

---

### Step 2: Import Google Fonts
**File to modify:** `frontend/styles/base.css`

Add the `@import` statement to the very top of `base.css` to load `Archivo Narrow` and `Inter` from Google Fonts:

```css
@import url('https://fonts.googleapis.com/css2?family=Archivo+Narrow:ital,wght@0,400;0,700;1,700&family=Inter:wght@400;600;700&display=swap');
```

---

### Step 3: Implement Buttons & Micro-Animations
**File to modify:** `frontend/styles/components.css`

1.  **Modify `.button` style** to be pill-shaped and add a click scale animation:
    ```css
    .button {
      @apply font-body-weight-bold inline-block rounded-full px-6 py-3 text-center transition-all duration-200 active:scale-95 border border-primary cursor-pointer;
      line-height: normal;
      height: fit-content;
    }
    ```
2.  **Add custom variants and hover states**:
    ```css
    .button-primary {
      @apply bg-primary text-contrast hover:bg-black hover:text-white;
    }

    .button-secondary {
      @apply bg-contrast text-primary hover:bg-surface-light;
    }
    ```
3.  **Add animations** for image hover, megamenu navigation underline, and button glows:
    ```css
    /* Smooth Image Scale on Card Hover */
    .group img {
      transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .group:hover img {
      transform: scale(1.06);
    }

    /* Button Glow and Scale on Hover */
    .button {
      transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .button:hover {
      box-shadow: 0 0 16px rgba(20, 161, 255, 0.5);
      transform: translateY(-1px);
    }
    .button:active {
      transform: translateY(1px) scale(0.98);
    }

    /* Megamenu Navigation Hover Underline Animation */
    header nav a {
      @apply relative py-1 font-heading font-bold uppercase tracking-wider text-sm transition-all duration-300 text-contrast/80 hover:text-electric-blue;
    }
    header nav a::after {
      content: '';
      @apply absolute bottom-0 left-0 w-full h-[2px] bg-electric-blue scale-x-0 origin-right transition-transform duration-300;
    }
    header nav a:hover::after {
      @apply scale-x-100 origin-left;
    }

    /* Header Icons Hover State */
    header button:hover, header a:hover {
      @apply text-electric-blue transition-colors duration-300;
    }
    ```

---

### Step 4: Redesign Product Card Layout
**File to modify:** `blocks/product-card.liquid`

Redesign the product card container. Apply sharp corners, borders, custom padding, and hover classes (`group`, `hover:border-primary`, `hover:shadow-...`):

```liquid
  <div
    class="relative group border border-border-subtle hover:border-primary transition-all duration-300 bg-contrast p-4 rounded-none hover:shadow-[0_4px_12px_rgba(0,0,0,0.08)]"
    {{ block.shopify_attributes }}
  >
    <a href="{{ card_product.url }}" class="absolute inset-0 overflow-hidden z-10">
      <span class="sr-only">{{ card_product.title }}</span>
    </a>
    <div class="grid snap-start gap-4 {% if wrapper_class != blank %} {{ wrapper_class }}{% endif %}">
      <div class="bg-surface-lighter aspect-square overflow-hidden rounded-none relative">
        {%- content_for 'block', type: 'image', id: 'image', lazy_load: lazy_load -%}
      </div>
      <div class="grid gap-1">
        <div class="font-heading text-lg font-bold uppercase group-hover:text-electric-blue transition-colors">
          {%- content_for 'block', type: 'text', id: 'heading' -%}
        </div>
        <div class="font-body text-sm text-text-secondary">
          {%- content_for 'block', type: 'price', id: 'price' -%}
        </div>
      </div>
    </div>
  </div>
```

---

### Step 5: Update Hero Image Banner Overlay
**File to modify:** `sections/image-banner.liquid`

Make the image banner text container use a cinematic dark overlay (`from-primary/75 to-transparent`) and white text (`text-contrast`) for maximum contrast and readable headings:

```liquid
  <div class="from-primary/75 to-transparent text-contrast *:data-[slot=text]:max-w-prose-narrow flex flex-col items-baseline justify-between gap-6 bg-gradient-to-t px-6 py-12 *:data-[slot=heading]:max-w-md sm:px-8 md:px-12 z-10">
    {%- content_for 'blocks' -%}
  </div>
```

---

### Step 6: Update Homepage Theme Content
**File to modify:** `templates/index.json`

Modify the headings and texts to match the Sportswear Catalog identity:

1.  Find the `"image_banner"` section:
    *   Change heading setting `"heading"` to: `"BREAK THE LIMIT"`
    *   Change text setting `"text"` to: `"<p><strong>Pushing the boundaries of human performance through technical innovation and minimalist design.</strong></p>"`
    *   Change button setting `"button_label"` to: `"SHOP COLLECTION"`
    *   Change button variant `"button_variant"` to: `""` (removes link styling so it renders as a pill button).
2.  Find the `"featured_collection"` section:
    *   Change heading setting `"heading"` to: `"TECHNICAL GEAR"`

---

### Step 7: Apply Dark Theme to Header & Logo
1.  **Header Styles (`sections/header.liquid`)**:
    Update the `container_class` and `input_class` variables to render `#1D1D1D` background and white text:
    ```liquid
    {%- liquid
      assign container_class = 'bg-primary text-contrast'
      assign input_class = 'focus:border-contrast/20 text-contrast placeholder:text-contrast/50'
    ...
    ```
2.  **Logo Styles (`blocks/_header-logo.liquid`)**:
    Change the `<a>` tag's class list to italic, uppercase, and tracking-tighter:
    ```liquid
    <a
      href="{{ routes.root_url }}"
      class="font-heading font-heading-weight flex h-full w-full flex-grow items-center justify-center self-stretch leading-[3rem] md:leading-[4rem] lg:inline lg:h-auto lg:w-auto lg:leading-none italic uppercase tracking-tighter text-contrast"
      {{ block.shopify_attributes }}
    >
      {{ shop.name }}
    </a>
    ```

---

### Step 8: Apply Dark Theme & Styled Menu to Footer
1.  **Footer Styles (`sections/footer.liquid`)**:
    Set footer container background to `bg-primary text-contrast`:
    ```liquid
    <footer
      role="contentinfo"
      class="{{ container_class }} bg-primary text-contrast min-h-[25rem] w-full grid-cols-1 border-b border-border-subtle/20 px-6 py-12 md:grid md:grid-flow-row md:grid-cols-2 md:items-start md:gap-8 md:px-8 lg:grid-cols-[repeat(auto-fill,minmax(260px,1fr))] lg:gap-12 lg:px-12"
    >
      ...
    </footer>
    ```
2.  **Footer Menu Links (`blocks/_footer-menu.liquid`)**:
    Update links to use `text-contrast/70` and transition to `text-contrast` on hover:
    ```liquid
    <a href="{{ link.url }}" class="text-contrast/70 hover:text-contrast transition-colors hover:underline text-sm">
      {{ link.title }}
    </a>
    ```

---

### Step 9: Show Remaining Stock (Sisa Stok) per Product
To show remaining stock on the product details page and have it update automatically when variant options change:

**File to modify:** `snippets/price.liquid`

Because the custom variant-switching script (`variant-selects.js`) dynamically swaps the contents of `div#price-[section-id]`, we can place the remaining stock warning inside the price snippet so it updates instantly!

Add the following code to the bottom of `snippets/price.liquid`:

```liquid
{%- comment -%} Show Remaining Stock (Sisa Stok) {%- endcomment -%}
{%- assign current_variant = target -%}
{%- if current_variant.inventory_management == 'shopify' -%}
  <div class="mt-4 flex items-center gap-2 text-sm font-body text-text-secondary">
    <!-- Status Indicator Dot -->
    <span class="inline-block w-2.5 h-2.5 rounded-full {% if current_variant.inventory_quantity > 5 %}bg-forest-green{% else %}bg-sport-red animate-pulse{% endif %}"></span>
    
    {%- if current_variant.inventory_quantity > 0 -%}
      Sisa Stok: <span class="font-bold text-primary">{{ current_variant.inventory_quantity }} unit</span>
    {%- else -%}
      Stok Habis
    {%- endif -%}
  </div>
{%- endif -%}
```

---

## 3. Local Verification

To run and verify the updates:
1.  Open terminal in project root.
2.  Run the local development server:
    ```bash
    npm run dev
    ```
3.  Open the local preview link in your browser and check:
    *   Megamenu underline slide transitions.
    *   Image zoom effect on card hover.
    *   Product detail page variant select updates the stock count automatically.
