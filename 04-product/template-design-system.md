# Template Design System

**Popcorn Media Platform - Template Creation & Design Guidelines**

This document provides comprehensive guidelines for designing and implementing storefront templates in the Popcorn Media platform, including design principles, component specifications, and technical requirements.

---

## Table of Contents

1. [Overview](#overview)
2. [Design Principles](#design-principles)
3. [Template Architecture](#template-architecture)
4. [Component Library](#component-library)
5. [Typography System](#typography-system)
6. [Color System](#color-system)
7. [Spacing & Layout](#spacing--layout)
8. [Responsive Design](#responsive-design)
9. [Animation Guidelines](#animation-guidelines)
10. [Template Creation Workflow](#template-creation-workflow)
11. [Quality Checklist](#quality-checklist)

---

## Overview

### What is a Template?

A template is a pre-designed storefront theme that tenants can select and customize with their own branding (colors, fonts, logos, images). Templates determine the visual identity and user experience of a dispensary's online store.

### Current Templates (5)

| Template | Target Market | Visual Style | Primary Use Case |
|----------|--------------|--------------|------------------|
| **Healing Buds Video** | Traditional clinics | Professional, trustworthy | Established dispensaries |
| **GTA Cannabis (Vice City)** | Urban dispensaries | Bold, retro, vibrant | Young adult demographic |
| **Wellness & Nature** | Holistic clinics | Calm, organic, earthy | Wellness-focused dispensaries |
| **Lovable** | Modern clinics | Clean, contemporary | Tech-savvy dispensaries |
| **Medical Professional** | Clinical settings | Corporate, authoritative | Hospital-affiliated clinics |

### Template Goals

**User Experience:**
- Fast page load (<2 seconds)
- Intuitive navigation
- Mobile-first design
- Accessibility (WCAG AA compliance)

**Business Impact:**
- Increase conversion rate (consultation submissions, product views)
- Build trust and credibility
- Differentiate dispensaries from competitors

---

## Design Principles

### 1. Customizability Over Perfection

**Principle:** Templates must look good with ANY brand colors and fonts.

**Guidelines:**
- Use CSS variables for ALL colors and fonts
- Avoid hardcoded colors in components
- Test with extreme color combinations (bright red + neon green)
- Ensure text remains readable with custom fonts

**Example:**
```css
/* ❌ Bad: Hardcoded color */
.button {
  background-color: #16a34a;
  color: white;
}

/* ✅ Good: CSS variable */
.button {
  background-color: var(--tenant-color-primary);
  color: var(--tenant-color-on-primary);
}
```

---

### 2. Content-First Design

**Principle:** Layout should adapt to varying content lengths.

**Guidelines:**
- No fixed heights on text containers
- Use `min-height` instead of `height`
- Test with short and long product descriptions
- Ensure images don't break layout if missing

**Example:**
```tsx
// ❌ Bad: Fixed height breaks long descriptions
<div className="h-48 overflow-hidden">
  <p>{product.description}</p>
</div>

// ✅ Good: Flexible height with max constraint
<div className="min-h-32 max-h-64 overflow-y-auto">
  <p>{product.description}</p>
</div>
```

---

### 3. Performance First

**Principle:** Templates must load quickly on mobile devices with slow internet.

**Guidelines:**
- Lazy load images below the fold
- Use Next.js `Image` component with optimized sizes
- Minimize JavaScript bundle size (<100KB gzipped)
- Avoid large videos (>10MB) or offer fallback images

**Performance Budget:**
- **First Contentful Paint (FCP):** <1.5 seconds
- **Largest Contentful Paint (LCP):** <2.5 seconds
- **Cumulative Layout Shift (CLS):** <0.1
- **Total Blocking Time (TBT):** <200ms

---

### 4. Trust & Credibility

**Principle:** Medical cannabis requires high trust signals.

**Guidelines:**
- Use professional imagery (avoid stock photos of people smoking)
- Display certifications, licenses, and trust badges
- Include testimonials and reviews
- Clear contact information (phone, email, address)
- Transparent pricing and policies

---

### 5. Accessibility (WCAG AA)

**Principle:** All users, including those with disabilities, can navigate the storefront.

**Guidelines:**
- **Color Contrast:** Text contrast ratio ≥ 4.5:1 (normal text), ≥ 3:1 (large text)
- **Keyboard Navigation:** All interactive elements accessible via Tab key
- **Screen Readers:** Use semantic HTML (h1, h2, nav, main, footer)
- **Focus Indicators:** Visible focus outlines on all interactive elements
- **Alt Text:** Descriptive alt text for all images

**Testing Tools:**
- Chrome Lighthouse (Accessibility score)
- axe DevTools browser extension
- WAVE Web Accessibility Evaluation Tool

---

## Template Architecture

### File Structure

```
templates/
└── {template-slug}/
    ├── index.tsx                  # Main template component
    ├── template.config.json       # Metadata and settings
    ├── defaults.json              # Default branding values
    ├── styles.css                 # Template-specific styles
    ├── components/
    │   ├── Hero.tsx               # Hero section component
    │   ├── Navigation.tsx         # Header/navigation
    │   ├── Footer.tsx             # Footer
    │   ├── ProductCard.tsx        # Product display card
    │   └── TestimonialSlider.tsx  # Testimonials carousel
    └── README.md                  # Template documentation
```

### template.config.json

```json
{
  "slug": "wellness-nature",
  "name": "Wellness & Nature",
  "description": "Calm, earthy design for wellness-focused dispensaries",
  "version": "1.0.0",
  "author": "Popcorn Media Design Team",
  "thumbnail": "/templates/wellness-nature/thumbnail.jpg",
  "previewUrl": "https://budstack.to/templates/wellness-nature/preview",
  "targetMarket": ["holistic-clinics", "wellness-centers"],
  "colorScheme": "light",
  "fonts": {
    "primary": "Inter",
    "heading": "Playfair Display"
  },
  "features": {
    "heroType": ["image", "video"],
    "navigation": "sticky",
    "footer": "multi-column",
    "animations": true
  },
  "requirements": {
    "logoFormat": ["png", "svg"],
    "heroImageRatio": "16:9",
    "minSupportedBrowsers": {
      "chrome": "90",
      "firefox": "88",
      "safari": "14",
      "edge": "90"
    }
  }
}
```

### defaults.json

Default branding values applied when tenant selects the template.

```json
{
  "primaryColor": "#16a34a",
  "secondaryColor": "#854d0e",
  "backgroundColor": "#fefce8",
  "textColor": "#1c1917",
  "fontFamily": "Inter",
  "headingFontFamily": "Playfair Display",
  "heroType": "image",
  "heroImageUrl": "/templates/wellness-nature/default-hero.jpg",
  "logoUrl": "/templates/wellness-nature/default-logo.png"
}
```

---

## Component Library

### Hero Section

**Purpose:** First impression, conveys brand identity and value proposition.

**Requirements:**
- Support both image and video backgrounds
- Minimum height: 60vh (viewport height)
- Responsive: Full-width on mobile, max-width 1920px on desktop
- Overlay text must be readable (use semi-transparent overlay if needed)

**Example Structure:**
```tsx
<section className="relative min-h-[60vh] flex items-center justify-center">
  {/* Background Image/Video */}
  {heroType === 'image' ? (
    <Image src={heroImageUrl} alt="Hero" fill className="object-cover" />
  ) : (
    <video autoPlay muted loop className="absolute inset-0 w-full h-full object-cover">
      <source src={heroVideoUrl} type="video/mp4" />
    </video>
  )}
  
  {/* Overlay */}
  <div className="absolute inset-0 bg-black/40" />
  
  {/* Content */}
  <div className="relative z-10 text-center text-white max-w-4xl px-4">
    <h1 className="text-5xl font-bold mb-4">
      Welcome to {businessName}
    </h1>
    <p className="text-xl mb-8">
      Your trusted source for medical cannabis
    </p>
    <Button size="lg" variant="primary">
      Start Consultation
    </Button>
  </div>
</section>
```

---

### Navigation Header

**Requirements:**
- Sticky on scroll (fixed position)
- Logo on left, navigation links center, CTA button right
- Mobile: Hamburger menu
- Smooth scroll to anchor links

**Accessibility:**
- Use `<nav>` semantic element
- Hamburger menu toggleable via Enter/Space key
- Close menu on Escape key

**Example:**
```tsx
<nav className="sticky top-0 z-50 bg-white shadow-md">
  <div className="container mx-auto flex items-center justify-between py-4 px-6">
    {/* Logo */}
    <Link href="/">
      <Image src={logoUrl} alt={businessName} width={120} height={40} />
    </Link>
    
    {/* Desktop Navigation */}
    <ul className="hidden md:flex space-x-6">
      <li><Link href="/about">About</Link></li>
      <li><Link href="/products">Products</Link></li>
      <li><Link href="/consultation">Consultation</Link></li>
      <li><Link href="/contact">Contact</Link></li>
    </ul>
    
    {/* CTA Button */}
    <Button href="/consultation" className="hidden md:block">
      Get Started
    </Button>
    
    {/* Mobile Menu Toggle */}
    <button className="md:hidden" onClick={toggleMenu}>
      <Menu size={24} />
    </button>
  </div>
</nav>
```

---

### Product Card

**Requirements:**
- Display product image, name, price, CBD/THC percentages
- Hover effect (scale, shadow)
- "View Details" button
- Responsive: 1 column (mobile), 3 columns (desktop)

**Example:**
```tsx
<div className="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-xl transition-shadow duration-300">
  {/* Product Image */}
  <div className="relative aspect-square">
    <Image
      src={product.images[0]}
      alt={product.name}
      fill
      className="object-cover"
    />
    {!product.available && (
      <div className="absolute inset-0 bg-black/60 flex items-center justify-center">
        <span className="text-white font-bold">Out of Stock</span>
      </div>
    )}
  </div>
  
  {/* Product Info */}
  <div className="p-4">
    <h3 className="text-lg font-semibold mb-2">{product.name}</h3>
    <div className="flex items-center justify-between mb-3">
      <span className="text-2xl font-bold">€{product.price}</span>
      <div className="text-sm text-gray-600">
        <span>CBD: {product.cbd_percentage}%</span>
        <span className="ml-2">THC: {product.thc_percentage}%</span>
      </div>
    </div>
    <Button fullWidth>View Details</Button>
  </div>
</div>
```

---

### Footer

**Requirements:**
- Multi-column layout (3-4 columns on desktop)
- Links to key pages (About, Products, Contact, Privacy, Terms)
- Social media icons (if tenant provides)
- Copyright notice
- "Powered by Popcorn Media" attribution (required, except Enterprise tier)

**Example:**
```tsx
<footer className="bg-gray-900 text-white py-12">
  <div className="container mx-auto px-6">
    <div className="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
      {/* Column 1: About */}
      <div>
        <h4 className="text-lg font-bold mb-4">About Us</h4>
        <p className="text-gray-400 text-sm">
          {businessName} is a trusted provider of medical cannabis products...
        </p>
      </div>
      
      {/* Column 2: Quick Links */}
      <div>
        <h4 className="text-lg font-bold mb-4">Quick Links</h4>
        <ul className="space-y-2">
          <li><Link href="/about">About</Link></li>
          <li><Link href="/products">Products</Link></li>
          <li><Link href="/consultation">Consultation</Link></li>
          <li><Link href="/contact">Contact</Link></li>
        </ul>
      </div>
      
      {/* Column 3: Legal */}
      <div>
        <h4 className="text-lg font-bold mb-4">Legal</h4>
        <ul className="space-y-2">
          <li><Link href="/privacy">Privacy Policy</Link></li>
          <li><Link href="/terms">Terms of Service</Link></li>
        </ul>
      </div>
      
      {/* Column 4: Contact */}
      <div>
        <h4 className="text-lg font-bold mb-4">Contact</h4>
        <p className="text-gray-400 text-sm">
          Email: info@{subdomain}.com<br />
          Phone: +351 123 456 789
        </p>
      </div>
    </div>
    
    {/* Copyright */}
    <div className="border-t border-gray-800 pt-6 text-center text-gray-400 text-sm">
      <p>© 2024 {businessName}. All rights reserved.</p>
      <p className="mt-2">
        Powered by <a href="https://popcornmedia.io" className="underline">Popcorn Media</a>
      </p>
    </div>
  </div>
</footer>
```

---

## Typography System

### Font Pairing

Each template should use 2 fonts maximum:
- **Heading Font:** Serif or display font (Playfair Display, Merriweather, Lora)
- **Body Font:** Sans-serif (Inter, Poppins, Roboto, Open Sans)

**Web Fonts:**
- Use Google Fonts (free, reliable CDN)
- Load fonts via `next/font/google` for optimal performance

**Example:**
```tsx
import { Inter, Playfair_Display } from 'next/font/google';

const inter = Inter({ subsets: ['latin'], variable: '--font-inter' });
const playfair = Playfair_Display({ subsets: ['latin'], variable: '--font-playfair' });

export default function RootLayout({ children }) {
  return (
    <html className={`${inter.variable} ${playfair.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

### Type Scale

Use a consistent type scale across all templates:

| Element | Size (Desktop) | Size (Mobile) | Weight | Line Height |
|---------|----------------|---------------|--------|-------------|
| H1 | 3rem (48px) | 2rem (32px) | 700 | 1.2 |
| H2 | 2.25rem (36px) | 1.75rem (28px) | 600 | 1.3 |
| H3 | 1.875rem (30px) | 1.5rem (24px) | 600 | 1.4 |
| H4 | 1.5rem (24px) | 1.25rem (20px) | 600 | 1.5 |
| H5 | 1.25rem (20px) | 1.125rem (18px) | 600 | 1.5 |
| Body | 1rem (16px) | 1rem (16px) | 400 | 1.6 |
| Small | 0.875rem (14px) | 0.875rem (14px) | 400 | 1.5 |

---

## Color System

### CSS Variables

All templates must use CSS variables for colors to enable tenant customization.

**Required Variables:**
```css
:root {
  /* Brand Colors */
  --tenant-color-primary: #16a34a;
  --tenant-color-secondary: #854d0e;
  --tenant-color-accent: #0ea5e9;
  
  /* Neutral Colors */
  --tenant-color-background: #ffffff;
  --tenant-color-surface: #f9fafb;
  --tenant-color-border: #e5e7eb;
  
  /* Text Colors */
  --tenant-color-text: #1f2937;
  --tenant-color-text-muted: #6b7280;
  --tenant-color-on-primary: #ffffff;
  
  /* Semantic Colors */
  --tenant-color-success: #10b981;
  --tenant-color-warning: #f59e0b;
  --tenant-color-error: #ef4444;
  --tenant-color-info: #3b82f6;
  
  /* Typography */
  --tenant-font-base: 'Inter', sans-serif;
  --tenant-font-heading: 'Playfair Display', serif;
}
```

### Color Contrast Testing

Use WebAIM Contrast Checker to ensure text is readable:
- **Normal Text:** 4.5:1 contrast ratio
- **Large Text (18px+):** 3:1 contrast ratio

**Example:**
- Primary green (#16a34a) on white background: 5.12:1 ✅
- Light gray text (#d1d5db) on white background: 2.38:1 ❌ (fails)

---

## Spacing & Layout

### Spacing Scale

Use a consistent spacing scale (8px base unit):

| Token | Value | Usage |
|-------|-------|-------|
| xs | 0.25rem (4px) | Icon padding, tight spacing |
| sm | 0.5rem (8px) | Small gaps, button padding |
| md | 1rem (16px) | Default spacing |
| lg | 1.5rem (24px) | Section padding |
| xl | 2rem (32px) | Large gaps |
| 2xl | 3rem (48px) | Section margins |
| 3xl | 4rem (64px) | Hero section padding |

### Layout Constraints

**Container Widths:**
- **Full Width:** 100% (hero sections, footers)
- **Wide:** Max 1536px (product grids, galleries)
- **Standard:** Max 1280px (default content)
- **Narrow:** Max 768px (blog posts, forms)

**Responsive Breakpoints:**
```css
/* Tailwind CSS breakpoints */
sm: 640px   /* Small tablets, large phones */
md: 768px   /* Tablets */
lg: 1024px  /* Small laptops */
xl: 1280px  /* Desktops */
2xl: 1536px /* Large desktops */
```

---

## Responsive Design

### Mobile-First Approach

Design for mobile (320px width) first, then enhance for larger screens.

**Example:**
```tsx
{/* Mobile: Stack vertically */}
<div className="flex flex-col space-y-4 md:flex-row md:space-y-0 md:space-x-6">
  <div className="w-full md:w-1/2">Column 1</div>
  <div className="w-full md:w-1/2">Column 2</div>
</div>
```

### Touch Targets

All interactive elements must be at least 44×44px for touch accessibility.

**Example:**
```css
/* ❌ Bad: Too small for touch */
.button {
  padding: 4px 8px;
}

/* ✅ Good: Sufficient touch target */
.button {
  padding: 12px 24px;
  min-height: 44px;
}
```

---

## Animation Guidelines

### Performance

- Use `transform` and `opacity` for animations (GPU-accelerated)
- Avoid animating `width`, `height`, `top`, `left` (causes layout reflow)
- Keep animations under 300ms (feels snappy)

**Example:**
```css
/* ✅ Good: GPU-accelerated */
.card {
  transition: transform 200ms ease, opacity 200ms ease;
}

.card:hover {
  transform: scale(1.05);
  opacity: 0.9;
}

/* ❌ Bad: Causes layout reflow */
.card:hover {
  width: 110%;
  height: 110%;
}
```

### Reduced Motion

Respect user preferences for reduced motion:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Template Creation Workflow

### 1. Design Phase (1 week)

**Deliverables:**
- Figma mockups (Homepage, Product Page, Contact Page)
- Color palette (3-5 colors)
- Font pairing
- Component wireframes

**Review Checklist:**
- Fits target market aesthetic
- Mobile and desktop mockups
- Accessibility contrast check
- Approved by Product Manager

---

### 2. Development Phase (3 weeks)

**Week 1: Core Components**
- Hero, Navigation, Footer
- Basic layout and routing
- CSS variables setup

**Week 2: Content Pages**
- About, Products, Contact pages
- Consultation form integration
- Responsive breakpoints

**Week 3: Polish & Testing**
- Animations and hover effects
- Cross-browser testing (Chrome, Firefox, Safari, Edge)
- Accessibility audit (Lighthouse, axe)
- Performance optimization (image lazy loading, code splitting)

---

### 3. QA & Launch (1 week)

**Testing:**
- Functional testing (all links work, forms submit)
- Visual regression testing (Percy, Chromatic)
- Performance testing (Lighthouse score > 90)
- Accessibility testing (WCAG AA compliance)

**Launch:**
- Deploy template to production
- Add to tenant-admin template selector
- Create documentation (README.md, video walkthrough)
- Announce in customer newsletter

---

## Quality Checklist

### Before Submitting Template for Review

**Functionality:**
- [ ] All pages load without errors
- [ ] Navigation links work correctly
- [ ] Forms submit successfully
- [ ] Responsive on mobile, tablet, desktop

**Design:**
- [ ] Matches Figma mockups
- [ ] Consistent spacing and alignment
- [ ] Typography hierarchy is clear
- [ ] Color contrast passes WCAG AA

**Performance:**
- [ ] Lighthouse Performance score > 90
- [ ] Images optimized (<500KB each)
- [ ] JavaScript bundle < 100KB
- [ ] Page loads in < 2 seconds on 3G

**Accessibility:**
- [ ] Lighthouse Accessibility score > 95
- [ ] Keyboard navigation works
- [ ] Screen reader compatible
- [ ] Alt text on all images

**Code Quality:**
- [ ] No console errors or warnings
- [ ] Code follows project style guide (Prettier, ESLint)
- [ ] CSS variables used for all colors and fonts
- [ ] Components are reusable and well-documented

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025
