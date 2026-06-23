# Home & Garden — Category Hub Page Spec v1.1 — FROZEN
## Full Anatomy · All Zones · Token-Interconnected

> **Canonical source:** `.cursor/rules/home-garden-vertical.mdc`
> Loaded alongside `home-garden-design-system.md`.
> **Synced:** June 2026
> When generating a category page, use this spec as the definitive layout guide.
> Use the SAME font pairing and color palette already chosen for the homepage.
> The mega menu nav and footer are identical to the homepage — reuse that exact HTML.
> Reading progress bar: NOT on category page (article.html only).

---

## WHAT A CATEGORY PAGE IS

A category hub serves as the entry point for a specific topic. It organises article and product content under a single theme, helping users discover content and filtering to their preferences.

**Key structural difference from Auto/Generic:**
- NO right sidebar — category pages are full-width
- Filtering is done via Style Filter Bar (top) and Room Type tabs — not sidebar checkboxes
- Visual-forward: the grid leads with atmospheric article images, not text lists

---

## CATEGORY PAGE — FULL ZONE MAP

```
┌──────────────────────────────────────────────────────────────┐
│  ZONE 1 — MEGA MENU NAV (sticky, identical to homepage)      │
│  Active tab highlighted for current category                  │
├──────────────────────────────────────────────────────────────┤
│  ZONE 2 — CATEGORY HERO                                       │
│  Breadcrumb · H1 · Description · Article count               │
├──────────────────────────────────────────────────────────────┤
│  ZONE 3 — STYLE FILTER BAR                                   │
│  All · Modern · Scandinavian · Coastal · Rustic · etc.       │
├──────────────────────────────────────────────────────────────┤
│  ZONE 4 — ROOM TYPE TABS                                     │
│  [Kitchen] [Bathroom] [Bedroom] [Living Room] [Garden] [All] │
├──────────────────────────────────────────────────────────────┤
│  ZONE 5 — PRIMARY ARTICLE GRID                               │
│  3-col standard article cards (serif headlines on cards)     │
│  + 1 Article Feature card (first slot or top row)           │
├──────────────────────────────────────────────────────────────┤
│  ZONE 6 — EDITORIAL INTERSTITIAL                             │
│  Full-width featured editorial card or interstitial banner   │
├──────────────────────────────────────────────────────────────┤
│  ZONE 7 — EDITORS' TESTED PRODUCT GRID                       │
│  "Tested & Reviewed" — 4-col product review card grid        │
├──────────────────────────────────────────────────────────────┤
│  ZONE 8 — SECOND ARTICLE GRID                                │
│  3-col article cards — second batch                          │
├──────────────────────────────────────────────────────────────┤
│  ZONE 9 — VIDEO STRIP                                        │
│  "Watch & Be Inspired" horizontal scroll                     │
├──────────────────────────────────────────────────────────────┤
│  ZONE 10 — NEWSLETTER CTA                                    │
│  Email capture, var(--c-tint) or var(--c-elevated) bg       │
├──────────────────────────────────────────────────────────────┤
│  ZONE 11 — MEGA FOOTER (identical to homepage)               │
└──────────────────────────────────────────────────────────────┘
```

---

## SECTION BACKGROUND SEQUENCE (max 3 values — FROZEN)

Only three backgrounds: `#FAFAF8` · `#FFFFFF` · `var(--c-tint)`. Never `#F4F4F1` as section bg.

```
Nav:                #FFFFFF (sticky)
Category Hero:      #FAFAF8
Style Filter Bar:   #FFFFFF (tight, no section padding)
Room Type Tabs:     #FFFFFF (tight, no section padding — visually attached to filter bar)
Primary Grid:       var(--c-tint)
Editorial Intrstl:  #FFFFFF
Editors' Tested:    #FAFAF8
Second Grid:        var(--c-tint)
Video Strip:        #FFFFFF
Newsletter:         var(--c-tint)
Footer:             #FFFFFF or var(--c-tint)
```

---

## ZONE DETAILS

### Zone 1 — Nav

Identical to homepage. The active tab in the bottom row must have the `active` class:

```css
.nav-tab.active {
  color: var(--c-ink);
  border-bottom: 2px solid var(--c-ink);
}
```

If on the "Interiors" category page, the "Interiors" tab is `active`.

---

### Zone 2 — Category Hero

```html
<section class="category-hero">
  <div class="container">

    <!-- Breadcrumb -->
    <nav class="breadcrumb" aria-label="Breadcrumb">
      <a href="#">Home</a>
      <span class="breadcrumb-sep">›</span>
      <span class="breadcrumb-current">Interiors</span>
    </nav>

    <!-- Hero content -->
    <div class="category-hero-content">
      <h1>Interiors</h1>
      <p class="category-description">
        Design inspiration, expert advice, and practical guides for every room
        in your home — from living room makeovers to small-space solutions.
      </p>
      <p class="category-meta">
        <span class="category-count">2,400+ articles</span>
        <span class="category-sep">·</span>
        <span class="category-updated">Updated daily</span>
      </p>
    </div>

  </div>
</section>
```

```css
.category-hero {
  background: #FAFAF8;
  padding: var(--sp-7) 0 var(--sp-5);
}
@media (min-width: 769px) {
  .category-hero { padding: var(--sp-8) 0 var(--sp-6); }
}
.breadcrumb {
  font-size: var(--fs-caption);
  color: var(--c-slate);
  margin-bottom: var(--sp-4);
  display: flex;
  align-items: center;
  gap: var(--sp-2);
}
.breadcrumb a { color: var(--c-slate); }
.breadcrumb a:hover { color: var(--c-accent); }
.breadcrumb-current { color: var(--c-ink); }
.category-hero h1 {
  font-family: var(--font-display);
  font-size: var(--fs-h1);
  color: var(--c-ink);
  margin-bottom: var(--sp-3);
}
.category-description {
  font-size: var(--fs-body-lg);
  color: var(--c-slate);
  max-width: 600px;
  line-height: var(--lh-relaxed);
  margin-bottom: var(--sp-3);
}
.category-meta {
  font-size: var(--fs-body-sm);
  color: var(--c-dust);
  display: flex;
  align-items: center;
  gap: var(--sp-2);
}
.category-count {
  font-family: var(--font-mono);
  color: var(--c-accent);
  font-weight: 500;
}
```

---

### Zone 3 — Style Filter Bar

```html
<div class="filter-bar-wrap">
  <div class="container">
    <div class="style-filter-bar" role="group" aria-label="Filter by style">
      <button class="filter-pill active">All</button>
      <button class="filter-pill">Modern</button>
      <button class="filter-pill">Scandinavian</button>
      <button class="filter-pill">Coastal</button>
      <button class="filter-pill">Rustic</button>
      <button class="filter-pill">Maximalist</button>
      <button class="filter-pill">Minimalist</button>
      <button class="filter-pill">Industrial</button>
      <button class="filter-pill">Boho</button>
      <button class="filter-pill">Farmhouse</button>
      <button class="filter-pill">Japandi</button>
    </div>
  </div>
</div>
```

```css
.filter-bar-wrap {
  background: #FFFFFF;
  border-bottom: 1px solid var(--c-border);
  padding: var(--sp-3) 0;
  position: sticky;
  top: var(--nav-h);
  z-index: 50;
}
.style-filter-bar {
  display: flex;
  gap: var(--sp-2);
  overflow-x: auto;
  scrollbar-width: none;
  -ms-overflow-style: none;
  padding-bottom: 2px;
}
.style-filter-bar::-webkit-scrollbar { display: none; }
.filter-pill {
  flex-shrink: 0;
  padding: 8px 16px;
  min-height: 44px;
  border-radius: var(--r-pill);
  font-family: var(--font-ui);
  font-size: var(--fs-body-sm);
  font-weight: 500;
  border: 1.5px solid var(--c-border);
  background: var(--c-surface);
  color: var(--c-slate);
  cursor: pointer;
  transition: all 0.2s var(--ease);
  white-space: nowrap;
}
.filter-pill.active,
.filter-pill:hover {
  background: var(--c-accent);
  border-color: var(--c-accent);
  color: #FFFFFF;
}
```

JS for filter pills (visual only — no actual filtering required in static prototype):
```javascript
document.querySelectorAll('.filter-pill').forEach(pill => {
  pill.addEventListener('click', function() {
    document.querySelectorAll('.filter-pill').forEach(p => p.classList.remove('active'));
    this.classList.add('active');
  });
});
```

---

### Zone 4 — Room Type Tabs

```html
<div class="room-tabs-wrap">
  <div class="container">
    <div class="room-type-tabs" role="tablist" aria-label="Filter by room type">
      <button class="room-tab active" role="tab">All Rooms</button>
      <button class="room-tab" role="tab">Living Room</button>
      <button class="room-tab" role="tab">Bedroom</button>
      <button class="room-tab" role="tab">Bathroom</button>
      <button class="room-tab" role="tab">Kitchen</button>
      <button class="room-tab" role="tab">Home Office</button>
      <button class="room-tab" role="tab">Outdoor</button>
      <button class="room-tab" role="tab">Small Spaces</button>
    </div>
  </div>
</div>
```

```css
.room-tabs-wrap {
  background: #FFFFFF;
  border-bottom: 1px solid var(--c-border);
  padding: 0;
}
.room-type-tabs {
  display: flex;
  gap: 0;
  overflow-x: auto;
  scrollbar-width: none;
}
.room-tab {
  flex-shrink: 0;
  padding: 14px 20px;
  min-height: 48px;
  font-family: var(--font-ui);
  font-size: var(--fs-body-sm);
  font-weight: 500;
  color: var(--c-slate);
  background: transparent;
  border: none;
  border-bottom: 2px solid transparent;
  cursor: pointer;
  transition: all 0.2s var(--ease);
  white-space: nowrap;
}
.room-tab.active,
.room-tab:hover {
  color: var(--c-ink);
  border-bottom-color: var(--c-ink);
}
```

JS for room tabs:
```javascript
document.querySelectorAll('.room-tab').forEach(tab => {
  tab.addEventListener('click', function() {
    document.querySelectorAll('.room-tab').forEach(t => t.classList.remove('active'));
    this.classList.add('active');
  });
});
```

---

### Zone 5 — Primary Article Grid

**Layout option A (Feature + Standard mix, preferred):**
```
DESKTOP:
┌─────────────────────────────┬──────────┬──────────┐
│                             │ Article  │ Article  │
│  ARTICLE FEATURE (3B)       │ Standard │ Standard │
│  Large card, left 2-of-3   ├──────────┼──────────┤
│  3:2 image, serif headline  │ Article  │ Article  │
│                             │ Standard │ Standard │
└─────────────────────────────┴──────────┴──────────┘
 + second row: 3-col standard cards
```

```html
<section class="primary-grid">
  <div class="container">
    <div class="primary-grid-top">
      <!-- Feature card (spans left 60%) -->
      <article class="card-feature">...</article>
      <!-- 2×2 side grid -->
      <div class="primary-side-grid">
        <article class="card-article-standard">...</article>
        <article class="card-article-standard">...</article>
        <article class="card-article-standard">...</article>
        <article class="card-article-standard">...</article>
      </div>
    </div>
    <!-- Second row: 3-col -->
    <div class="cards-grid cards-grid--3col" style="margin-top: var(--sp-5);">
      <article class="card-article-standard">...</article>
      <article class="card-article-standard">...</article>
      <article class="card-article-standard">...</article>
    </div>
    <!-- Load more -->
    <div class="load-more-wrap">
      <button class="btn-load-more">Load More Articles</button>
    </div>
  </div>
</section>
```

```css
.primary-grid { background: #FFFFFF; padding: var(--sp-7) 0; }
@media (min-width: 769px) { .primary-grid { padding: var(--sp-8) 0; } }

.primary-grid-top {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-5);
  margin-bottom: var(--sp-5);
}
@media (min-width: 1024px) {
  .primary-grid-top { grid-template-columns: 3fr 2fr; }
}
.primary-side-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--sp-4);
}
.btn-load-more {
  display: block;
  margin: var(--sp-7) auto 0;
  padding: 12px 32px;
  border: 1.5px solid var(--c-ink);
  border-radius: var(--r-sm);
  background: transparent;
  color: var(--c-ink);
  font-family: var(--font-ui);
  font-size: var(--fs-body);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s var(--ease);
  min-height: 48px;
}
.btn-load-more:hover {
  background: var(--c-ink);
  color: #FFFFFF;
}
```

**Card article headline typography — H&G card rule:**
All article card headlines in the category grid use `var(--font-display)`:
```css
.card-article-standard .card-headline,
.card-feature .card-headline {
  font-family: var(--font-display);
  font-size: var(--fs-h4);  /* 22px for standard, var(--fs-h2) for feature */
  line-height: var(--lh-tight);
}
```

---

### Zone 6 — Editorial Interstitial

Full-width editorial feature that appears between the two article grid sections:

```html
<section class="editorial-interstitial">
  <div class="container">
    <div class="editorial-feature-card">
      <!-- Atmospheric image: 3:2 or 16:9 -->
      <div class="ef-image-wrap">
        <img src="..." alt="..." loading="lazy" />
      </div>
      <div class="ef-content">
        <span class="category-tag">Featured</span>
        <h2>Coastal Grandmother Style Is the Design Trend Everyone's Talking About</h2>
        <p>Linen, wicker, seashells, and the colours of the shore. We asked interior
        designers how to bring this warm, nostalgic aesthetic home.</p>
        <a href="#" class="btn-primary">Read More</a>
      </div>
    </div>
  </div>
</section>
```

```css
.editorial-interstitial {
  background: #FAFAF8;
  padding: var(--sp-7) 0;
}
@media (min-width: 769px) { .editorial-interstitial { padding: var(--sp-8) 0; } }
.editorial-feature-card {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-5);
  background: var(--c-surface);
  border-radius: var(--r-xl);
  overflow: hidden;
  border: 1px solid var(--c-border);
}
@media (min-width: 769px) {
  .editorial-feature-card { grid-template-columns: 3fr 2fr; }
}
.ef-image-wrap { aspect-ratio: 3/2; }
.ef-content {
  padding: var(--sp-6);
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: var(--sp-4);
}
.ef-content h2 {
  font-family: var(--font-display);
  font-size: var(--fs-h2);
  line-height: var(--lh-snug);
  color: var(--c-ink);
}
.ef-content p {
  font-size: var(--fs-body-lg);
  color: var(--c-slate);
  line-height: var(--lh-relaxed);
}
```

---

### Zone 7 — Editors' Tested Product Grid

```html
<section class="editors-tested">
  <div class="container">
    <div class="section-header">
      <div>
        <h2>Tested & Reviewed</h2>
        <p class="section-sub">Products our editors have actually used in their homes</p>
      </div>
      <a href="#" class="see-all-link">See all reviews →</a>
    </div>
    <div class="cards-grid cards-grid--4col">
      <!-- 4× Product Review Cards (compact versions) -->
    </div>
  </div>
</section>
```

```css
.editors-tested {
  background: var(--c-elevated);
  padding: var(--sp-7) 0;
}
@media (min-width: 769px) { .editors-tested { padding: var(--sp-8) 0; } }
```

---

### Zone 8 — Second Article Grid

Same pattern as Zone 5 primary grid, but without the feature card — straight 3-col grid:

```html
<section class="secondary-grid">
  <div class="container">
    <div class="section-header">
      <h2>More in Interiors</h2>
      <a href="#" class="see-all-link">See all →</a>
    </div>
    <div class="cards-grid cards-grid--3col">
      <!-- 6× Article Standard cards -->
    </div>
  </div>
</section>
```

---

### Zone 9 — Video Strip

```html
<section class="video-strip-section">
  <div class="container">
    <div class="section-header">
      <div>
        <h2>Watch & Be Inspired</h2>
        <p class="section-sub">Room tours, how-to guides, and garden walkthroughs</p>
      </div>
    </div>
    <div class="video-strip-scroll">
      <!-- 5–6 video thumbnail cards (16:9, play icon overlay) -->
    </div>
  </div>
</section>
```

```css
.video-strip-section {
  background: #FAFAF8;
  padding: var(--sp-7) 0;
}
@media (min-width: 769px) { .video-strip-section { padding: var(--sp-8) 0; } }
```

---

### Zone 10 — Newsletter CTA

Full-width, tinted bg, email capture. NEVER dark background.

```html
<section class="newsletter-section">
  <div class="container">
    <div class="newsletter-inner">
      <h2>Get the Best Home Ideas in Your Inbox</h2>
      <p>Join 2.1 million home enthusiasts. Weekly inspiration, expert tips,
      and our editors' favourite finds — delivered every Thursday.</p>
      <form class="newsletter-form">
        <input type="email" class="newsletter-input" placeholder="Your email address" />
        <button type="submit" class="btn-primary">Subscribe</button>
      </form>
      <p class="newsletter-legal">
        By subscribing, you agree to our Privacy Policy. Unsubscribe anytime.
      </p>
    </div>
  </div>
</section>
```

---

## RESPONSIVE BEHAVIOUR SUMMARY

| Zone | Mobile (< 640px) | Tablet (640–1023px) | Desktop (1024px+) |
|---|---|---|---|
| Category hero | 1-col, compact | 1-col, comfortable | 1-col, spacious |
| Style Filter Bar | Horizontal scroll | Horizontal scroll | Full row |
| Room Type Tabs | Horizontal scroll | Horizontal scroll | Full row |
| Primary grid | 1-col all cards | Feature full-width + 2-col side | Feature 3/5 + 2×2 side |
| Editorial interstitial | Image top, text below | Split 3:2 image + text | Split 3:2 image + text |
| Editors' Tested | 2-col | 2-col | 4-col |
| Secondary grid | 1-col | 2-col | 3-col |
| Video strip | Horizontal scroll | Horizontal scroll | Horizontal scroll |

---

## CATEGORY TYPES

The same template is used for all category types, with content adjusted:

| Category | H1 | Description focus | Palette suggestion (approved only) |
|---|---|---|---|
| Interiors | Interiors | Design ideas for every room | P18 Sky Blue or P10 Teal Authority |
| Garden | Garden | Growing, planting, outdoor living | P14 Forest Trust or P03 Sage Green |
| DIY Projects | DIY Projects | Step-by-step guides, weekend projects | P10 Teal Authority or P18 Sky Blue |
| Kitchen | Kitchen | Design, appliances, organisation | P10 Teal Authority or P03 Sage Green |
| Cleaning | Cleaning | Guides, tips, product reviews | P10 Teal Authority or P03 Sage Green |
| Organisation | Organisation | Decluttering, storage solutions | P03 Sage Green or P18 Sky Blue |
| Shop | Shop | Best tested products, editors' picks | P10 Teal Authority or P14 Forest Trust |

---

*Home & Garden Category Hub Spec v1.1 — FROZEN*
*11 zones — No sidebar, full-width grid with Style Filter Bar + Room Type Tabs*
*Depends on: base-design-system.md + home-garden-design-system.md*
