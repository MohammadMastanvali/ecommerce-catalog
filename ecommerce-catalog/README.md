# NexaStore — Premium E-Commerce Product Catalog

> A fully responsive, production-grade product catalog web application built with modern HTML5, CSS3, and JavaScript.

**Developer:** MD Mastanvali  
**Email:** mastanvalimd54@gmail.com  
**GitHub:** https://github.com/MohammadMastanvali  
**LinkedIn:** https://www.linkedin.com/in/md-mastanvali-539756296/

---

## Live Demo

Deploy the single `index.html` file to Netlify, Vercel, or GitHub Pages — no build step required.

---

## Project Overview

NexaStore is a fully client-side e-commerce product catalog showcasing professional frontend engineering. It features a dark-mode luxury aesthetic, smooth client-side routing, shopping cart with localStorage persistence, product search and filtering, and a responsive layout that works across all screen sizes.

---

## Features

### Core Functionality
- **Client-Side Routing** — seamless SPA navigation between Home, Products, Product Detail, About, and Contact pages with no page reloads
- **Product Search** — real-time search dropdown in the navbar plus a full-page search bar on the Products page
- **Category Filtering** — filter by 8 product categories (Electronics, Fashion, Home, Sports, Books, Beauty, Gaming, Food)
- **Sort & View Controls** — sort by featured / price / rating / name; toggle between grid and list view
- **Product Detail Pages** — full product info, quantity selector, related products section, and breadcrumb navigation
- **Shopping Cart** — slide-in cart panel, add/remove items, quantity management, order total calculation, and simulated checkout
- **Wishlist** — persistent wishlist with per-card toggle
- **Contact Form** — validated contact form with subject categories

### Performance & Architecture
- **Zero dependencies** — pure HTML5, CSS3, and vanilla JavaScript (no frameworks, no build tools)
- **localStorage persistence** — cart and wishlist survive page refreshes
- **CSS Custom Properties** — full theming system using CSS variables
- **Lazy animations** — CSS `animation-delay` for staggered card reveals
- **Responsive images** — emoji-based product visuals with hardware-accelerated CSS transforms
- **Semantic HTML** — proper landmark roles, accessible button labels
- **Modular JS** — clean separation of state, render, and event handler functions

### Design
- Custom dark-mode luxury aesthetic with `Syne` (display) and `DM Sans` (body) typefaces
- Noise texture overlay for depth
- Glassmorphism card effects with `backdrop-filter: blur`
- CSS Grid with `auto-fill / minmax` for fluid responsive layouts
- Smooth transitions and micro-interactions throughout

---

## Pages

| Page | Route Key | Description |
|------|-----------|-------------|
| Home | `home` | Hero section, category strip, featured products, CTA banner |
| Products | `products` | Full catalog with search, filter, sort, and view toggle |
| Product Detail | `detail` | Individual product with quantity control and related items |
| About | `about` | Mission, tech stack, developer profile with links |
| Contact | `contact` | Validated contact form + developer contact info |

---

## Project Structure

```
ecommerce-catalog/
├── index.html        ← Complete application (single-file SPA)
└── README.md         ← This file
```

The entire application ships as a single `index.html` file — styles, scripts, and markup are all co-located for maximum portability and zero-dependency deployment.

---

## Installation & Running Locally

**Option 1 — Open directly:**
```
open index.html
```

**Option 2 — Local dev server (recommended):**
```bash
# Using Python
python3 -m http.server 3000

# Using Node.js
npx serve .

# Using VS Code
# Install "Live Server" extension → Right-click index.html → Open with Live Server
```

Then visit `http://localhost:3000`

---

## Deployment

### Netlify (recommended)
1. Drag-and-drop the `ecommerce-catalog/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop)
2. Your site is live instantly at a `*.netlify.app` URL

### Vercel
```bash
npm i -g vercel
cd ecommerce-catalog
vercel --prod
```

### GitHub Pages
1. Push `index.html` to a GitHub repository
2. Go to Settings → Pages → Source: `main` branch
3. Your site publishes at `https://<username>.github.io/<repo>`

### Render
1. Create a new **Static Site** on [render.com](https://render.com)
2. Connect your GitHub repo
3. Build command: *(leave empty)*
4. Publish directory: `.`

---

## Data & Customization

All product data lives in the `PRODUCTS` array inside `index.html`. Each product follows this schema:

```javascript
{
  id: 1,
  name: 'Product Name',
  category: 'electronics',      // matches CATEGORIES[].id
  emoji: '🎧',                  // product visual
  price: 299,
  originalPrice: 399,           // null if no discount
  rating: 4.8,
  reviews: 2341,
  badge: 'hot',                 // 'hot' | 'new' | 'sale' | null
  description: 'Full description…',
  features: ['Feature 1', 'Feature 2', 'Feature 3', 'Feature 4'],
  tags: ['audio', 'wireless'],  // used for search
  bg: 'rgba(108,99,255,0.1)',   // card background tint
}
```

To add categories, extend the `CATEGORIES` array.

---

## Browser Support

| Browser | Version |
|---------|---------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

---

## License

MIT — free to use, modify, and distribute.

---

*Built with passion by MD Mastanvali · 2025*
