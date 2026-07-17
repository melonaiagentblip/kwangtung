# Kwang Tung — Website Build Plan, Tech Stack & SEO Strategy

## 1. Project Purpose

Build a **modern, fast, SEO-optimized restaurant website** for Kwang Tung Chinese Restaurant (Paisley) to replace the current BigCommerce-based site. The new site must:

- Drive **dine-in visits** and **takeaway orders**
- Impress local Google Maps searchers ("Chinese restaurant Paisley")
- Provide a fast, mobile-first experience over the current BigCommerce store
- Establish clear online ordering (or phone ordering) as the primary call-to-action
- Showcase 50+ years of heritage and family-run authenticity

---

## 2. Tech Stack

| Layer | Technology | Reasoning |
|----|----|----|
| **Framework** | Next.js 14+ (App Router) | Excellent SEO via SSR/SSG, great DX, ecosystem maturity, fast page loads |
| **Language** | TypeScript | Type safety for a growing site; avoids JS bugs |
| **Styling** | Tailwind CSS | Utility-first, rapid development, small bundle, easy responsive design |
| **Components** | Headless UI / shadcn/ui or custom components | Lightweight, no bloat — restaurant site doesn't need a full component library |
| **Icons** | Google Material Symbols (via CDN) | Brand-appropriate icons: `phone_forwarded`, `restaurant`, `directions_walk`, `visibility` |
| **Fonts** | Google Fonts | Inter or Noto Sans SC (for any Chinese characters); fast, free, reliable CDN |
| **Hosting** | Netlify | Easy deployment, CDN built-in, serverless functions for form handling, free SSL |
| **Forms** | Netlify Forms (Netlify Build Hooks) | No backend needed — contact forms and reservation requests handled by Netlify's free form processing |
| **Animations** | Framer Motion or simple Tailwind transitions | Subtle entrance animations: fade-in menu items, hover effects on food cards |
| **Deployment** | Netlify + GitHub/GitHub Actions | Push to `main` = auto deploy; zero-config CI/CD with Netlify |
| **Analytics** | Plausible or Google Analytics 4 | Privacy-friendly optional add-on for tracking page views and CTA clicks |
| **Image handling** | Next.js Image component + WebP output | Auto-optimization, lazy loading, responsive srcsets |

### Why this stack over alternatives?

- **React/Vue/Svelte?** React with Next.js has the largest ecosystem for restaurant sites, SEO docs, and Netlify integration.
- **Why no Strapi/WP?** Unnecessary CMS overhead — menu content is mostly static PDFs/tables; not a blog.
- **Why not Shopify/Gojek/BurgerWeb?** Built for general eCommerce — too much noise for a pure restaurant site.

---

## 3. Site Architecture & Pages

### Core Pages (must-have)

| Page | Route | Purpose | Priority |
|------|-------|---------|----------|
| **Home** | `/` | Hero CTA ("Order Now" / "Call 0141 889 9586"), heritage story, dining experience, menu preview | P0 |
| **Menu** | `/menu` | Full menu with category filters (Soups, Starters, Mains, Curry, Satay, Vegetarian, etc.) | P0 |
| **Special Set Dinners** | `/special-set-dinners` | Table-of-Set-Dinners section with prices and * notes | P0 |
| **About Us** | `/about` | Full heritage story (Lee family, 1960s history), photos | P1 |
| **Contact / Location** | `/contact` | Google Maps embed, address, phone, Facebook link, hours, directions | P1 |
| **Delivery & Collection** | `/delivery-collection` | Online ordering instructions, phone number, pickup/delivery zones | P2 |

### SEO Pages (should-have)

| Page | Route | Purpose | Priority |
|------|-------|---------|----------|
| **Kids Menu** | `/kids-menu` | Dedicated kids dishes page — families search for this specifically | P1 |
| **European Dishes** | `/european-dishes` | Separate European menu (unique selling point vs. other Chinese places) | P1 |
| **Drinks / Wine List** | `/drinks` | Wine, beer, spirits selection as an upsell signal | P2 |
| **Snack Boxes** | `/snack-boxes` | Combo/bundle deals page for takeaway orders | P2 |

### Legal (auto-generated at deploy time)

- `/privacy-policy` — standard restaurant privacy page
- `/terms` — takeaway/terms of service brief policy
- `/cookie-policy` — GDPR compliance

---

## 4. Homepage Layout (above-the-fold + below)

```
+-----------------------------------------------------------+
| NAV: [Logo] [Home] [Menu] [Special Sets] [About]         |
|       [Contact]           [📞 Call 0141 889 9586]        |
+-----------------------------------------------------------+
| HERO SECTION                                               |
|   H1: Authentic Chinese Restaurant in Paisley             |
|   Subtitle: Serving the community for over 50 years       |
|   CTAs:  [Order Online]   [Get Directions]               |
|   Background: Full-width hero image of signature dish     |
+-----------------------------------------------------------+
| OUR STORY (trust builder)                                  |
|   Family-owned since 1986, one of Paisley's first         |
|   Chinese restaurants from the sixties...                 |
+-----------------------------------------------------------+
| MENU HIGHLIGHTS (3 cols cards: Starters / Mains / Sets)    |
|   Preview 6-8 items with photos + prices                 |
+-----------------------------------------------------------+
| DINING EXPERIENCE                                          |
|   Relaxed atmosphere • Air-conditioned • Full bar        |
+-----------------------------------------------------------+
| MENU CATEGORIES (grid of category cards)                  |
|   Starters • Mains • Curry • Satay • Set Dinners         |
|   Kids • European • Desserts • Drinks                    |
+-----------------------------------------------------------+
| CTA STRIP                                                    |
|   "Ready to eat?" [Order Phone]  or  [View Full Menu]  |
+-----------------------------------------------------------+
| TESTIMONIALS (3 Google/Facebook reviews)                  |
+-----------------------------------------------------------+
| FOOTER                                                       |
|   Address + Map • Hours • Phone • Facebook              |
|   Copyright © KWang Tung Chinese Restaurant               |
+-----------------------------------------------------------+
```

---

## 5. SEO Strategy

### 5.1 On-Page SEO (every page)

| Element | Implementation |
|---------|---------------|
| **Title tags** | Keyword-rich: "Authentic Chinese Restaurant Paisley | Kwang Tung" |
| **Meta descriptions** | 150-160 chars, action-oriented with phone number |
| **H1 tags** | One per page, includes primary keyword ("Chinese Restaurant Paisley") |
| **Schema markup (JSON-LD)** | LocalBusiness + Restaurant schema on all pages with name, address, phone, geo-coordinates, menu URL |
| **Open Graph** | Full OG tags for Facebook/WhatsApp sharing of menu links |
| **Twitter Cards** | Summary with food image |

### 5.2 Technical SEO

| Element | Implementation |
|---------|---------------|
| **Server-side rendering (SSR)** | Next.js generates full HTML server-side — Google sees the complete menu markup, not a JS-rendered SPA |
| **Static site generation (SSG)** | Pre-build all pages at deploy time for instant load speeds |
| **Sitemap.xml** | Auto-generated by Next.js (`next-sitemap`) deployed to `/sitemap.xml` |
| **robots.txt** | Standard /sitemap + no-index on any admin paths |
| **Canonical URLs** | Prevents duplicate content issues (e.g., menu PDF vs. page) |
| **Image alt text** | All food images include descriptive alt tags for accessibility and image search |
| **Loading performance** | Lighthouse target: >95 on Performance, Accessibility, SEO, Best Practices scores |
| **Core Web Vitals** | Target CWV passing — fast LCP (<2.5s), low INP (<200ms), stable layout shifts (CLS < 0.1) |

### 5.3 Local SEO (critical for restaurant success)

| Element | Implementation | Benefit |
|---------|---------------|---------|
| **Google Maps embed** | On /contact page with exact coords of 39-41 George Street, Paisley | Builds local trust + appears in "near me" searches |
| **NAP consistency** | Name/Address/Phone (Kwang Tung Chinese Restaurant, 39-41 George Street, Paisley, PA1 2JY, +441418899586) exact match on site + Google Business Profile | Dominates local search results |
| **Google Business Profile** | Ensure GBP is claimed and updated to reflect new website URL | Appears in Maps + local pack |
| **Structured data: Restaurant menu** | JSON-LD `menu` attribute with food items, prices, categories | Menu items appear directly in Google search results |
| **Local landing pages / FAQs** | "Best Chinese in Paisley" FAQ section on /about | Captures long-tail local queries |

### 5.4 Content SEO (long-term)

- Add a **"Reviews & Testimonials"** page that pulls from Google Reviews or Facebook — fresh content signals for crawlers
- Embed **food photos with file names like `kung-pao-chicken-kwang-tung.jpg`** (keyword-rich filenames → Google Image search traffic)
- After launch, add a small **"News" blog section** later for events, seasonal menus, holidays specials — gives organic search a reason to re-crawl

---

## 6. SEO Business Impact

| Current problem | New site fix | Business result |
|-----------------|-------------|-----------------|
| Pages load slowly (BigCommerce) | Next.js SSG → instant loads | Lower bounce rate → more menu views → more orders |
| Menu hidden in paginated link-jungle | Full HTML menu with category filters and images | Customers see prices immediately → faster order decision |
| No phone number visibility on page | Phone number in every nav bar + hero + footer section | Direct calls increase from easy-to-access CTA |
| No local SEO (no schema, no Google Maps) | LocalBusiness schema + interactive map | Shows up in "Chinese restaurant near me" searches |
| No food photography on site | Dedicated photo gallery for dishes and interior | Emotional appeal → dine-in visits increase |
| Mobile-inexperience navigation | Tailwind mobile-first responsive layout | 70%+ of searchers are on mobile — they get a seamless flow |
| Not optimized for takeaway keywords | Separate "Takeaway" CTA with clear phone + online path | Direct takeaway orders go up |

---

## 7. Build Phases

### Phase 1 — MVP (2-3 weeks)
1. Set up Next.js project, Tailwind, TypeScript config
2. Build home page with hero, heritage story, menu preview, CTA strip
3. Full menu page with category sidebar and food cards (price + image per item)
4. About page with full history story
5. Contact page with Google Maps embed
6. Mobile-responsive across all pages
7. Netlify deployment wired up

### Phase 2 — Enhancements (1-2 weeks)
8. Special Set Dinners page
9. European Dishes + Kids Menu pages
10. Drinks/Wine List page
11. Food photo integration for top 25 dishes
12. Google Business Profile schema on every page

### Phase 3 — Polish (1 week)
13. Testimonials section with 3-4 real Google/Facebook reviews
14. Subtle animations (Framer Motion entrance effects, hover transitions)
15. Performance audit and optimization (Core Web Vitals)
16. Submit sitemap to Google Search Console + Bing Webmaster Tools

### Phase 4 — Optional (ongoing)
17. News/blog section for seasonal specials and events
18. Online ordering integration (or link to existing BigCommerce checkout)
19. Multi-language option (English + Chinese/Simplified characters via Google Fonts Noto Sans SC)

