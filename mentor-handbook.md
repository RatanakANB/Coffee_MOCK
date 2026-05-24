# CozyBrew & Co. — Beginner Frontend & UI/UX Mentor Handbook
## Building a Modern, Minimal Lifestyle E-Commerce Website (Pure HTML & Tailwind CSS)

Welcome, future developer! As your mentor, I have crafted this handbook to help you conquer one of the most exciting milestones in web development: **building your first real-world, responsive website that looks professionally designed.**

You might have never coded before, layouts might feel like a puzzle, and computer terms might seem intimidating. That is completely normal! This guide is designed specifically for you. We will replace random coding with **systematic visual pattern recognition**, teaching you to think exactly like a senior designer in Figma and a senior developer in code.

---

## 🗺️ PART 1: The Blueprint & Sitemap

Before writing a single line of code, professional teams map out their project. This prevents you from getting lost in a maze of files.

### The Sitemap
Our project contains exactly three beginner-safe pages, sharing the same header (navbar) and footer.

```mermaid
graph TD
    A[Home Page index.html] -->|Click Product Card| B[Product Listing Page products.html]
    A -->|Click Buy Now| C[Product Detail Page product-detail.html]
    B -->|Click Product Grid Item| C
    style A fill:#fdfbf7,stroke:#854d0e,stroke-width:2px
    style B fill:#fdfbf7,stroke:#854d0e,stroke-width:2px
    style C fill:#fdfbf7,stroke:#854d0e,stroke-width:2px
```

### Layout Hierarchy Trees
Think of a web page like a set of nesting dolls. Large sections hold smaller containers, which hold components, which hold text or buttons. Let's look at the skeletal structure of our pages:

#### 1. Home Page Structure
*   **Header / Navbar** (Contains Logo, Nav Items, Cart & Search Status)
*   **Main Container**
    *   **Hero Section** (Split view: Left Text Panel, Right Visual Hero Card)
    *   **Categories Section** (Visual Grid Container -> Category Card Repeaters)
    *   **Featured Products Grid** (Responsive Flex Grid -> Standard Product Cards)
    *   **Promotional Banner** (Text Container + Call-to-Action Buttons)
*   **Footer** (Sitemap links, Social placeholders, Copyright)

#### 2. Product Listing Page Structure
*   **Header / Navbar**
*   **Main Container** (Full width container with padding)
    *   **Breadcrumbs** (Inline inline text links pointing to current path)
    *   **Split Sidebar Layout** (Responsive Flexbox layout)
        *   **Left Column: Simple Sidebar Filters** (Category checkmarks, Price slider visual mockup)
        *   **Right Column: Product Grid Container** (Layout: grid-cols-1 md:grid-cols-2 lg:grid-cols-3)
            *   *Standard Product Cards repeated 6–9 times*
    *   **Pagination UI** (Centered navigation blocks: Prev, Pages, Next)
*   **Footer**

#### 3. Product Detail Page Structure
*   **Header / Navbar**
*   **Main Container**
    *   **Breadcrumbs**
    *   **Two-Column Split Layout** (Stacked on mobile, side-by-side on desktop)
        *   **Left Column: Large Product Image Mock** (Shadows + Rounded Corners)
        *   **Right Column: Product Info & Pricing**
            *   Category & Title Heading
            *   Price Display
            *   Short Description
            *   Quantity UI Selector & Add to Cart button (No JS required!)
    *   **Related Products Carousel** (Repeat Grid with Standard Product Cards)
*   **Footer**

---

## 🎨 PART 2: CozyBrew Unified Design System

To make a website feel premium (like Apple or Nike), we must strictly adhere to a **Design System**. Instead of using random colors, text sizes, or margins on every element, we use a curated system of tokens.

### 🎨 Color Palette (Cozy Minimal Coffee Theme)
We use a soft, modern neutral palette that feels high-end, friendly, and warm.

| Palette Role | Figma Variable | Tailwind Class | Recommended Use Case |
| :--- | :--- | :--- | :--- |
| **Canvas Background** | Cream-Light | `bg-stone-50` / `bg-[#FAF9F6]` | Page-level background, clean canvas |
| **Section Accent** | Sand-Warm | `bg-stone-100` / `bg-[#F5F3EF]` | Background for sidebars, filters, subtle bands |
| **Primary Text** | Espresso-Deep | `text-stone-900` | Bold headings, main page text (high contrast) |
| **Secondary Text** | Latte-Muted | `text-stone-500` | Subtitles, product category labels, breadcrumbs |
| **Accent Primary** | Amber-Warm | `bg-amber-800` / `hover:bg-amber-900` | Active buttons, primary highlights, links |
| **Borders** | Border-Light | `border-stone-200` | Clean dividers, card borders, form outlines |

---

### 📏 The Spacing & Alignment Grid (8px Rule)
Designers and frontend engineers never guess spacing. They use the **8-pixel rule**. All margins, paddings, and gaps must be multiples of 8. Tailwind makes this extremely simple:

*   **8px** = `p-2` / `m-2` / `gap-2` (Subtle inline spacing between icons and text)
*   **16px** = `p-4` / `m-4` / `gap-4` (Standard padding inside cards, default spacing)
*   **24px** = `p-6` / `m-6` / `gap-6` (Spacious inner gutters for desktop containers)
*   **32px** = `p-8` / `m-8` / `gap-8` (Great distance between sections or larger visual cards)
*   **64px** = `py-16` / `my-16` (Deep breath room above and below major page components)

---

### 📐 Borders, Corners & Shadows
To maintain visual consistency across all components:
- **Rounded Corners**: Always use `rounded-2xl` (16px in Figma) for primary elements like Cards, Images, and Banner blocks. Use `rounded-lg` (8px in Figma) for smaller interactive items like Buttons and Badges.
- **Shadow System**: Use `shadow-sm` for standard cards to give them a premium, floating appearance. Use `shadow-md` on hover to make elements look responsive and alive. Avoid heavy, dark black shadows.

---

### 🔠 Typography System (Outfit / Inter Inspired)
We use clean, legible, modern sans-serif typography.

- **Hero Title**: `text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight text-stone-900`
- **Section Heading**: `text-2xl md:text-3xl font-bold tracking-tight text-stone-900`
- **Product Card Title**: `text-base font-semibold text-stone-900`
- **Price Label**: `text-lg font-bold text-stone-900`
- **Subtext / Meta info**: `text-xs md:text-sm text-stone-500 tracking-wide`

---

## 🛠️ PART 3: Figma to Tailwind Blueprint

### The Auto-Layout Mindset
When you look at a design in Figma, how do you know which Tailwind layout tool to use? Follow this absolute beginner guide:

```text
┌────────────────────────────────────────────────────────┐
│ Figma "Auto Layout" Direction                          │
├──────────────────────────┬─────────────────────────────┤
│ Vertical (Downwards)     │  Use Flex-Col: `flex flex-col`
├──────────────────────────┼─────────────────────────────┤
│ Horizontal (Sideways)    │  Use Flex-Row: `flex flex-row`
├──────────────────────────┼─────────────────────────────┤
│ Multidirectional Grid   │  Use CSS Grid: `grid grid-cols-N`
└──────────────────────────┴─────────────────────────────┘
```

#### The Container Guard (`max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`)
Never let your website stretch to the very edges of the monitor! Always wrap your major sections inside a container guard:
- `max-w-7xl`: Limits the content width to `1280px` on extra-wide screens (the professional standard).
- `mx-auto`: Centers this container horizontally on the screen.
- `px-4 sm:px-6 lg:px-8`: Adds responsive padding on the left and right, ensuring text never touches the display borders on mobile phones.

---

## 🏗️ PART 4: Unified Reusable Components Inventory

Let's study the anatomy of our design parts. By writing a master template for these, we can copy-paste them with high confidence across all pages.

### 🍱 The Reusable Product Card
This is our primary listing component. Look at how visual hierarchy is structured:

```text
┌──────────────────────────────────────┐
│  [Image Mock] (rounded-2xl)          │ <-- Visual Anchor
├──────────────────────────────────────┤
│  CATEGORY (text-xs uppercase muted)   │ <-- Level 1 Text
│  Product Name (text-base bold)       │ <-- Level 2 Text (Main)
│  $ Price (text-sm font-semibold)     │ <-- Level 3 Text (Sub-action)
├──────────────────────────────────────┤
│  [ Add to Cart Button ] (rounded-lg) │ <-- Reusable Action Component
└──────────────────────────────────────┘
```

Here is the perfect Tailwind-crafted semantic code block for this card:

```html
<!-- Reusable Product Card Component -->
<article class="group relative bg-white border border-stone-200/80 rounded-2xl p-3 transition-all duration-300 hover:shadow-lg hover:-translate-y-1">
  <!-- Image Box -->
  <div class="aspect-square w-full overflow-hidden rounded-xl bg-stone-100">
    <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&q=80&w=600" 
         alt="Cozy Espresso Blend" 
         class="h-full w-full object-cover object-center transition-all duration-300 group-hover:scale-105" />
  </div>
  
  <!-- Info Container -->
  <div class="mt-4 flex flex-col gap-1.5">
    <span class="text-xs uppercase tracking-wider text-amber-800 font-semibold">Signature Blend</span>
    <h3 class="text-base font-semibold text-stone-900">
      <a href="product-detail.html">
        <span class="absolute inset-0"></span> <!-- Clickable Card Trick! -->
        Cozy Morning Roast
      </a>
    </h3>
    <div class="flex items-center justify-between mt-1 z-10 relative">
      <span class="text-lg font-bold text-stone-900">$18.00</span>
      <button class="bg-stone-950 text-white text-xs font-semibold px-3 py-1.5 rounded-lg hover:bg-amber-850 transition-colors duration-200">
        Add
      </button>
    </div>
  </div>
</article>
```

---

### 🖱️ Reusable Buttons (The Master Action Sheet)
A website with different kinds of buttons looks cluttered. We use strictly two styles:

```html
<!-- Primary Accent Button -->
<button class="inline-flex items-center justify-center bg-amber-800 hover:bg-amber-900 text-white font-semibold px-6 py-3 rounded-xl transition-all duration-200 shadow-sm text-sm tracking-wide">
  Buy Signature Blend
</button>

<!-- Secondary Neutral Outline Button -->
<button class="inline-flex items-center justify-center border border-stone-300 hover:bg-stone-100 text-stone-900 font-semibold px-6 py-3 rounded-xl transition-all duration-200 text-sm tracking-wide">
  Learn More
</button>
```

---

## 🚫 PART 5: Common Beginner Pitfalls & Mentoring Wisdom

### ⚠️ Pitfall 1: Random Div Nesting (Div-itis)
*   **The Mistake**: Wrapping every single word or image in three layers of `<div>` tags because you don't know how layout spacing works.
*   **The Cure**: Follow the rule of semantic containers! Only use `<div>` or `<section>` when you are establishing a new flex direction, background band, or custom responsive grid. Keep your structure clean and shallow.

### ⚠️ Pitfall 2: Arbitrary Values Everywhere
*   **The Mistake**: Writing code like `w-[327px]` or `p-[17.5px]` because you want pixel-perfection.
*   **The Cure**: Trust your spacing scale! Stick to Tailwind default sizes: `p-4`, `p-6`, `p-8`. Real design is clean, flexible, and adaptive. Using the uniform Tailwind scale naturally creates a consistent grid system.

### ⚠️ Pitfall 3: Style Leakage & Color Overdose
*   **The Mistake**: Using 5 colors, multiple fonts, and completely different layout styles on every screen.
*   **The Cure**: Use our Neutral Coffee Color Palette for the entire project. This builds visual rhythm, which makes a portfolio look like it was designed by a professional studio rather than an absolute beginner.

---

---

## 🚀 Suggested Build Order for Beginners

When building this project, do not build everything at once! Instead, follow this secure visual block roadmap:

1.  **Step 1: Set up the Project skeleton** (Initialize folders, link Tailwind CDN in `<head>`).
2.  **Step 2: Build the Header & Footer once** (Test responsiveness on your mobile phone or browser inspector).
3.  **Step 3: Lay down the Home Page sections** (Hero, Categories, Featured Cards grid, Promotional banner).
4.  **Step 4: Clone the layout file for `products.html`** (Replace the home body with sidebar filters and a large 3x3 layout product grid).
5.  **Step 5: Build `product-detail.html`** (Implement the large two-column preview layout, customize action inputs, link standard card recommendations below).

---

## 📐 PART 6: The Modern Tailwind & HTML Element Blueprint

To help you build elements with rapid speed and precision, we have generated a dedicated **Master Reference Blueprint**:
- [blueprint.md](file:///C:/Users/zient/.gemini/antigravity-ide/scratch/cozybrew-shop/blueprint.md)

Open this file in your workspace directory to access copy-paste templates and detailed explanations for:
- Standard screen alignment wrapper bounds (`max-w-7xl mx-auto px-4`)
- Flexbox vs. CSS Grid multi-column stack recipes
- Pure CSS clickless dropdown triggers (`group-hover:block`)
- Absolute element overlay layouts (such as floating "Best Seller" badges)
- Shadow elevations and custom mouse cursor hover micro-animations

*Let's build a masterpiece together. Step forward into the codebase!*

