# Forest Design System

Nature-inspired design system built on **Tailwind CSS v4**. Forest-tinted greens, glassmorphism, Apple-style animations, and ready-to-use component classes.

## Quick Start

### 1. Install Tailwind CSS v4

```bash
npm install tailwindcss @tailwindcss/postcss
```

### 2. Add fonts to your `<head>`

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600;700&family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

### 3. Import in your CSS

**Full bundle (everything):**
```css
@import "tailwindcss";
@import "./css/forest.css";
```

**Individual imports (tree-shake):**
```css
@import "tailwindcss";
@import "./css/forest-theme.css";       /* Colors, tokens, base */
@import "./css/forest-components.css";   /* Buttons, cards, forms, etc. */
@import "./css/forest-utilities.css";    /* Glass, gradients, shadows */
@import "./css/forest-animations.css";   /* Keyframes + utility classes */
@import "./css/forest-print.css";        /* Print styles */
```

### 4. PostCSS config

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

## Color Palette

| Name | Hex | CSS Class |
|------|-----|-----------|
| Forest | `#04202C` | `text-forest`, `bg-forest` |
| Evergreen | `#304040` | `text-evergreen`, `bg-evergreen` |
| Pine | `#5B7065` | `text-pine`, `bg-pine` |
| Fog | `#C9D1C8` | `text-fog`, `bg-fog` |
| Moss | `#9EADA3` | `text-moss`, `bg-moss` |

All `gray-*`, `slate-*`, and `violet-*` Tailwind classes are remapped to forest-tinted greens.

## Component Classes

### Buttons
```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-icon"><svg>...</svg></button>
<button class="btn btn-cta">Download</button>
```

### Cards
```html
<div class="card">Standard card</div>
<div class="card-section">Section container</div>
<div class="card-stat">
  <div class="card-stat__label">Label</div>
  <div class="card-stat__value">1,234</div>
  <div class="card-stat__desc">Description</div>
</div>
<div class="card-hero">
  <h1 class="card-hero__title">Hero</h1>
  <p class="card-hero__desc">Description</p>
</div>
```

### Forms
```html
<label class="label">Name</label>
<input class="input" placeholder="Type here...">
<input class="input input--error" placeholder="Error state">
<select class="select">...</select>
<textarea class="textarea"></textarea>
```

### Tables
```html
<div class="table-wrapper">
  <table class="table">
    <thead><tr><th>Column</th></tr></thead>
    <tbody><tr><td>Data</td></tr></tbody>
  </table>
</div>
```

### Badges
```html
<span class="badge badge-active">Active</span>
<span class="badge badge-error">Error</span>
<span class="tag">VMIP3S0</span>
```

### Navigation
```html
<header class="navbar">...</header>
<aside class="sidebar">
  <a class="sidebar-link active">Dashboard</a>
  <a class="sidebar-link">Settings</a>
</aside>
```

### Loading
```html
<div class="loading-dots"><span></span><span></span><span></span></div>
<div class="skeleton" style="width:200px;height:16px;"></div>
```

### Toasts
```html
<div class="toast toast-success">Saved!</div>
<div class="toast toast-error">Failed</div>
```

## Utility Classes

### Glassmorphism
```html
<div class="glass">Standard glass</div>
<div class="glass-strong">Opaque glass</div>
<div class="glass-subtle">Light glass</div>
```

### Gradients
```html
<div class="gradient-primary">Forest→Pine</div>
<div class="gradient-dark">Hero background</div>
<span class="gradient-text">Gradient text</span>
```

### Shadows
```html
<div class="shadow-soft">Neutral shadow</div>
<div class="shadow-forest">Forest-tinted</div>
<div class="shadow-forest-lg">Elevated</div>
```

### Animations
```html
<div class="animate-fadeIn">Fades in</div>
<div class="animate-fadeInUp">Slides up + fades</div>
<div class="animate-scaleIn">Scales in</div>
<div class="animate-slideUp">Slides up (16px)</div>
<div class="animate-slideInLeft">From left</div>
<div class="animate-slideInRight">From right</div>
```

### Stagger
```html
<div class="stagger-children">
  <div class="animate-fadeInUp">1st (60ms)</div>
  <div class="animate-fadeInUp">2nd (120ms)</div>
  <div class="animate-fadeInUp">3rd (180ms)</div>
</div>
```

### Hover Presets
```html
<div class="hover-lift">Lifts on hover</div>
<div class="hover-scale">Scales on hover</div>
<div class="hover-glow">Glows on hover</div>
```

### Print
```html
<div class="no-print">Hidden when printing</div>
<section class="print-break-before">New page</section>
<table class="print-avoid-break">Won't split</table>
```

## Typography

| Font | Role | Class |
|------|------|-------|
| Sora | Display / Headings | `.font-display` |
| DM Sans | Body / UI | Default on `body` |
| JetBrains Mono | Code / Tags | `.font-mono` |

## Design Rules

1. **Light mode only** — No dark mode, never
2. **Forest-first** — `#04202C` is the primary action color
3. **Glassmorphism** — Use `glass` / `glass-strong` for floating elements
4. **Apple easing** — `cubic-bezier(0.25, 0.1, 0.25, 1)` for all transitions
5. **Minimum font** — Never smaller than 12px (`text-xs`)
6. **SVG icons** — Always inline SVG, never HTML entities
7. **Page background** — Always `bg-gray-50` (#F7F8F7), never pure white

## Docs

Detailed patterns for each component category in the `docs/` folder:

| File | Content |
|------|---------|
| `00-foundation.md` | Colors, typography, tokens |
| `01-buttons.md` | All button variants |
| `02-cards.md` | Cards, glass, hero sections |
| `03-forms.md` | Inputs, selects, textareas |
| `04-navigation.md` | Navbar, sidebar, breadcrumbs |
| `05-feedback.md` | Toasts, loading, badges |
| `06-tables.md` | Tables, pagination |
| `07-layout.md` | Grid, spacing, responsive |
| `08-animations.md` | Keyframes, transitions |
| `09-print.md` | Print styles |

## License

MIT
