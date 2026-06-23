# Home & Garden — Article Page Spec v1.1 — FROZEN
## Full Anatomy · Three Article Types · Zone-by-Zone

> **Canonical source:** `.cursor/rules/home-garden-vertical.mdc`
> Loaded alongside `home-garden-design-system.md`.
> **Synced:** June 2026. No Advertiser Disclosure. No Trust Signal Bar.
> When generating an article page, use this spec as the definitive layout guide.
> Use the SAME font pairing and color palette already chosen for the homepage.
> The mega menu nav and footer are identical to the homepage — reuse that exact HTML.
> Reading progress bar: THIS PAGE ONLY — not homepage or category.

---

## WHAT AN ARTICLE PAGE IS

An article page is a long-form content piece. In H&G publishing it takes three forms:

**Type A — How-To / Guide** (Good Housekeeping pattern):
- Topic: cleaning guides, DIY projects, garden care, step-by-step how-tos, maintenance guides
- Single column layout, no sidebar
- Has: numbered H2 steps, Materials/Tools list box, Pro Tip callouts, product grid at end
- Editorial trust copy in author row or "Why Trust Us" widget — no disclosure bar
- Examples: "How to Clean Grout Without Scrubbing", "How to Repaint a Room in a Weekend"

**Type B — Best-Of / Product Review** (The Spruce pattern):
- Topic: product rankings, tested reviews, "best of" lists, buyer's guides
- Two-column layout: body + LEFT sticky sidebar TOC
- Has: "Top Picks" quick-reference strip at top, multi-retailer price rows per product, "Why Trust Us" block
- Trust signal is inline with header: "Updated [date]" + tester attribution
- Examples: "The 25 Best Bathtubs of 2026", "The 12 Best Robot Vacuums We Tested"

**Type C — Room Inspiration / Editorial** (BHG / Real Simple pattern):
- Topic: room makeovers, decorating ideas, style guides, room tours, "X ideas" articles
- Single column layout, optional 2-col intro on desktop
- Has: style tags, inline "Shop the Look" widget, pull quotes, dual author block at end
- Trust signal: author + expert reviewer attribution
- Examples: "10 Small Living Room Ideas", "Coastal Style: How to Bring the Look Home"

**The LLM picks the type automatically** based on topic keywords:
- "how to", "guide", "clean", "fix", "DIY", "make", "build", "grow", "steps" → Type A
- "best", "top", "review", "tested", "rated", "comparison", "vs", "buy" → Type B
- "ideas", "inspiration", "room", "makeover", "style", "design", "tour", "look" → Type C

---

## READING PROGRESS BAR

On article.html ONLY. Fixed at top, above nav (z-index: 200):

```css
.reading-progress {
  position: fixed;
  top: 0;
  left: 0;
  width: 0%;
  height: 3px;
  background: var(--c-accent);
  z-index: 200;
  transition: width 0.1s linear;
}
```

```javascript
window.addEventListener('scroll', () => {
  const doc = document.documentElement;
  const scrollTop = doc.scrollTop || document.body.scrollTop;
  const scrollHeight = doc.scrollHeight - doc.clientHeight;
  const progress = (scrollTop / scrollHeight) * 100;
  document.querySelector('.reading-progress').style.width = progress + '%';
});
```

---

## TYPE A — HOW-TO / GUIDE ARTICLE

### Zone Map

```
┌──────────────────────────────────────────────────────────────┐
│  READING PROGRESS BAR (fixed, 3px, accent color)             │
├──────────────────────────────────────────────────────────────┤
│  ZONE 1 — MEGA MENU NAV (sticky, identical to homepage)      │
├──────────────────────────────────────────────────────────────┤
│  ZONE 2 — PRE-ARTICLE BAR (breadcrumb only)                  │
│  Breadcrumb: Home › Category › Article title                 │
├──────────────────────────────────────────────────────────────┤
│  ZONE 3 — ARTICLE HEADER                                     │
│  H1 headline · Deck/excerpt · Author · Date · Share bar      │
├──────────────────────────────────────────────────────────────┤
│  ZONE 4 — HERO IMAGE (full-width, 16:9)                      │
├──────────────────────────────────────────────────────────────┤
│  ZONE 5 — ARTICLE BODY (single column, max-width 720px)      │
│  Key Takeaways box                                           │
│  Intro paragraphs                                            │
│  Materials/Tools list box                                    │
│  Numbered H2 steps (Step 1. · Step 2. · etc.)               │
│  Pro Tip callout boxes (inline)                              │
│  Did You Know? callout boxes (inline)                        │
│  Watch Next video embed (near end)                           │
│  Product recommendations grid (4-col, at end of article)     │
├──────────────────────────────────────────────────────────────┤
│  ZONE 6 — AUTHOR BIO CARD                                    │
│  72px avatar · name · credential · bio · social links        │
├──────────────────────────────────────────────────────────────┤
│  ZONE 7 — RELATED ARTICLES                                   │
│  "You Might Also Like" — 3-col Article Standard card grid    │
├──────────────────────────────────────────────────────────────┤
│  ZONE 8 — NEWSLETTER CTA                                     │
│  Email capture, var(--c-tint) bg — NEVER dark                │
├──────────────────────────────────────────────────────────────┤
│  ZONE 9 — MEGA FOOTER (identical to homepage)               │
└──────────────────────────────────────────────────────────────┘
```

---

### Zone 2 — Pre-Article Bar (breadcrumb only)

```
Layout: [Breadcrumb only — full width, no disclosure bar]

Breadcrumb:
  Home › Cleaning › How to Clean Grout
  - Font: var(--font-ui), var(--fs-caption) 13px
  - Color: var(--c-slate)
  - Separator: › character
  - Last item: var(--c-ink), not a link
```

**Removed (frozen):** Advertiser Disclosure bar · Trust Signal Bar commission strip

---

### Zone 3 — Article Header

```
[CATEGORY TAG — light tint pill (reference templates) OR neutral caps if that theme variant was chosen at generation]

H1 — Article headline
  - var(--font-display), var(--fs-h1), lh-tight
  - max-width 720px

Deck/excerpt — 1–2 sentence summary
  - var(--font-ui), var(--fs-body-lg) 18px, var(--c-slate)
  - max-width 680px

Author row:
  [Avatar 40px circular] [Author name, bold] · [Senior Home Editor] · [June 5, 2026] · [8 min read]

Social share bar:
  [Copy Link] [X] [Facebook] [Pinterest] [Email]
  Inline SVG icons, 20px, var(--c-slate), 44px touch targets
```

---

### Zone 4 — Hero Image

Full-width within article column (720px max), 16:9 ratio. Caption below in `var(--fs-caption)`, `var(--c-dust)`.

```css
.article-hero-image {
  width: 100%;
  aspect-ratio: 16/9;
  border-radius: var(--r-lg);
  overflow: hidden;
  margin: var(--sp-6) 0;
}
.article-hero-caption {
  font-size: var(--fs-caption);
  color: var(--c-dust);
  text-align: center;
  margin-top: var(--sp-2);
}
```

---

### Zone 5 — Article Body (Type A)

```css
.article-body {
  max-width: 720px;
  margin: 0 auto;
  font-family: var(--font-ui);
  font-size: var(--fs-body-lg);    /* 18px */
  line-height: var(--lh-loose);    /* 1.7 */
}
.article-body p { margin-bottom: var(--sp-5); }

.article-body h2 {
  font-family: var(--font-display);
  font-size: var(--fs-h2);
  font-weight: 600;
  margin-top: var(--sp-8);
  margin-bottom: var(--sp-4);
  color: var(--c-ink);
}

.article-body h3 {
  font-family: var(--font-ui);    /* H3 in article body = UI font */
  font-size: var(--fs-h3);
  font-weight: 600;
  margin-top: var(--sp-6);
  margin-bottom: var(--sp-3);
}
```

**Key Takeaways box:**
```html
<div class="callout-takeaways">
  <h3>Key Takeaways</h3>
  <ul>
    <li>Mix baking soda with hydrogen peroxide for a natural grout cleaner</li>
    <li>Let the cleaner sit for several minutes before scrubbing</li>
    <li>Sealing grout after cleaning prevents future staining</li>
  </ul>
</div>
```
```css
.callout-takeaways {
  background: var(--c-tint);
  border-radius: var(--r-lg);
  padding: var(--sp-5);
  margin: var(--sp-6) 0;
}
.callout-takeaways h3 {
  font-family: var(--font-ui);
  font-size: var(--fs-h6);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--c-accent);
  margin-bottom: var(--sp-3);
}
.callout-takeaways li {
  font-size: var(--fs-body);
  color: var(--c-ink);
  padding: 4px 0;
  padding-left: var(--sp-5);
  position: relative;
}
```

**Materials/Tools list box** (before Step 1):
```html
<div class="materials-box">
  <h3>What You'll Need</h3>
  <div class="materials-grid">
    <div>
      <h4>Materials</h4>
      <ul>
        <li>Baking soda</li>
        <li>Hydrogen peroxide</li>
        <li>CLR Foaming Cleaner</li>
      </ul>
    </div>
    <div>
      <h4>Tools</h4>
      <ul>
        <li>Stiff-bristle brush</li>
        <li>Rubber gloves</li>
        <li>Squeegee</li>
      </ul>
    </div>
  </div>
  <div class="materials-meta">
    <span>[clock SVG] 30–60 minutes</span>
    <span>[$-sign SVG] Est. $15–$30</span>
    <span>[star SVG] Difficulty: Easy</span>
  </div>
</div>
```

Mono font for numbers in time/cost.

**Numbered H2 steps:**
Steps are H2 headings, not visual step cards. Pattern:
```html
<h2 id="step-1">Step 1. Mix the cleaning solution</h2>
<p>Mix 3/4 cup household chlorine bleach with 1 gallon water...</p>

<div class="callout-pro-tip">
  <svg .../> <!-- check-circle icon -->
  <div>
    <span class="callout-label">Pro Tip</span>
    <p>For a ready-made option, try CLR Brilliant Bath Foaming Cleaner — it skips the mixing step entirely.</p>
  </div>
</div>

<h2 id="step-2">Step 2. Apply to grout lines</h2>
<p>Wearing rubber gloves, use a stiff brush to apply...</p>
```

**Product recommendations grid** (end of article):
```html
<section class="article-products">
  <h2>Related Products</h2>
  <div class="cards-grid cards-grid--4col">
    <!-- 4× Product Compact cards -->
  </div>
</section>
```

**Watch Next video embed:**
```html
<div class="watch-next">
  <h3>Watch Next</h3>
  <div class="video-thumb">
    <img src="..." alt="..." loading="lazy" />
    <div class="video-play-icon"><svg .../></div>
  </div>
  <p class="video-title">How to Deep Clean a Bathroom in 30 Minutes</p>
  <span class="video-duration">8:24</span>
</div>
```

---

## TYPE B — BEST-OF / PRODUCT REVIEW ARTICLE

### Zone Map

```
┌──────────────────────────────────────────────────────────────┐
│  READING PROGRESS BAR                                        │
├──────────────────────────────────────────────────────────────┤
│  ZONE 1 — MEGA MENU NAV                                      │
├──────────────────────────────────────────────────────────────┤
│  ZONE 2 — PRE-ARTICLE BAR (breadcrumb only)                  │
├──────────────────────────────────────────────────────────────┤
│  ZONE 3 — ARTICLE HEADER                                     │
│  Category tag · H1 · Deck · Updated date · Author · Share   │
├──────────────────────────────────────────────────────────────┤
│  ZONE 4 — "IN THIS ARTICLE" JUMP BOX                         │
│  Anchor links: Top Picks · Reviews · What to Look For ·     │
│  Why Trust Us                                                │
├──────────────────────────────────────────────────────────────┤
│  ZONE 5 — TOP PICKS QUICK REFERENCE STRIP                    │
│  2-col card grid: "Best [type]" + name + price + "Jump ↓"   │
├─────────────────────┬────────────────────────────────────────┤
│  ZONE 6             │  ZONE 7 — ARTICLE BODY                 │
│  LEFT SIDEBAR       │  H2 Product Sections:                  │
│  (sticky, 260px)    │   "Best Alcove" → H3 Product Name     │
│                     │   Product image (white bg, 4:3)        │
│  TOC: mirrors       │   Multi-retailer price block           │
│  "In This Article"  │   Review text (2–3 paragraphs)        │
│  links             │   Specs line                            │
│  Highlights active  │   "Other [type]s We Like" sub-list    │
│  section on scroll  │                                        │
│                     │  H2: "What to Look For"               │
│  [Ad unit 300×250]  │   Educational buying guide            │
│                     │                                        │
├─────────────────────┴────────────────────────────────────────┤
│  ZONE 8 — "WHY TRUST [PUBLICATION]" BLOCK                    │
│  Editor bio + expert citations list                          │
├──────────────────────────────────────────────────────────────┤
│  ZONE 9 — "MORE FROM [PUBLICATION]" RECIRC                   │
│  4-col Article Standard card grid                            │
├──────────────────────────────────────────────────────────────┤
│  ZONE 10 — MEGA FOOTER                                       │
└──────────────────────────────────────────────────────────────┘
```

---

### Zone 3 — Article Header (Type B)

```
[CATEGORY TAG — "Bathrooms" or "Vacuums" etc.]

H1 — "The 25 Best Bathtubs of 2026, According to Our Testers"
  - var(--font-display), var(--fs-h1), lh-tight

Deck — "We spent 80 hours testing bathtubs in real bathrooms to find the best options for every space and budget."
  - var(--font-ui), 18px, var(--c-slate)

Meta row: Updated June 5, 2026 · By Sarah Mitchell, Senior Home Editor · "Why Trust Us" link
Social share bar
```

---

### Zone 4 — "In This Article" Jump Box

```html
<nav class="in-this-article" aria-label="Jump to section">
  <h3>In This Article</h3>
  <a href="#top-picks">Our Top Picks</a>
  <a href="#best-alcove">Best Alcove</a>
  <a href="#best-freestanding">Best Freestanding</a>
  <a href="#best-soaking">Best Soaking</a>
  <a href="#what-to-look-for">What to Look For</a>
  <a href="#why-trust-us">Why Trust Us</a>
</nav>
```

---

### Zone 5 — Top Picks Quick Reference Strip

```html
<section class="top-picks" id="top-picks">
  <h2>Our Top Picks</h2>
  <div class="top-picks-grid">
    <div class="top-pick-card">
      <span class="pick-label">Best Alcove</span>
      <p class="pick-name">Kohler Underscore Alcove Bathtub</p>
      <p class="pick-price">from $1,076</p>
      <a href="#best-alcove" class="pick-link">Jump to Review ↓</a>
    </div>
    <!-- repeat for each top pick -->
  </div>
</section>
```

```css
.top-picks-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--sp-4);
  margin-top: var(--sp-5);
}
@media (min-width: 1024px) {
  .top-picks-grid { grid-template-columns: repeat(4, 1fr); }
}
.top-pick-card {
  background: var(--c-elevated);
  border-radius: var(--r-lg);
  padding: var(--sp-4);
}
.pick-label {
  font-size: var(--fs-caption);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--c-accent);
  display: block;
  margin-bottom: var(--sp-2);
}
.pick-name {
  font-family: var(--font-ui);
  font-size: var(--fs-body);
  font-weight: 600;
  color: var(--c-ink);
  margin-bottom: var(--sp-2);
}
.pick-price {
  font-family: var(--font-mono);
  font-size: var(--fs-body-sm);
  color: var(--c-slate);
  margin-bottom: var(--sp-3);
}
.pick-link {
  font-size: var(--fs-caption);
  color: var(--c-accent);
  display: flex;
  align-items: center;
  gap: 4px;
}
```

---

### Zone 6 — Left Sidebar (Type B)

```css
/* Two-column layout wrapper */
.article-layout-b {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-6);
}
@media (min-width: 1024px) {
  .article-layout-b {
    grid-template-columns: 260px 1fr;
    align-items: start;
  }
}

/* Sticky left sidebar */
.article-sidebar-left {
  position: sticky;
  top: calc(var(--nav-h) + var(--sp-5));
  max-height: calc(100vh - var(--nav-h) - var(--sp-10));
  overflow-y: auto;
  scrollbar-width: none;
}
.sidebar-toc a {
  display: block;
  font-size: var(--fs-body-sm);
  color: var(--c-slate);
  padding: 6px 0 6px var(--sp-4);
  border-left: 2px solid var(--c-border);
  transition: all 0.2s;
}
.sidebar-toc a.active,
.sidebar-toc a:hover {
  color: var(--c-accent);
  border-left-color: var(--c-accent);
}
```

JS for active sidebar highlighting:
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      document.querySelectorAll('.sidebar-toc a').forEach(a => a.classList.remove('active'));
      const id = entry.target.getAttribute('id');
      const link = document.querySelector(`.sidebar-toc a[href="#${id}"]`);
      if (link) link.classList.add('active');
    }
  });
}, { rootMargin: '-20% 0px -70% 0px' });
document.querySelectorAll('.article-body h2[id]').forEach(h => observer.observe(h));
```

---

### Zone 7 — Article Body (Type B — Product Sections)

Each product category is an H2 section. Each specific product is H3.

```html
<section id="best-alcove">
  <h2>Best Alcove Bathtub</h2>

  <h3>Kohler Underscore Alcove Bathtub</h3>

  <div class="product-entry">
    <div class="product-image-wrap">
      <!-- 4:3 product image, white/neutral bg -->
      <img src="..." alt="Kohler Underscore bathtub" loading="lazy" />
      <span class="tested-badge">
        <!-- checkmark SVG -->
        We Tested This
      </span>
    </div>

    <!-- Multi-retailer price block -->
    <div class="retailer-block">
      <div class="retailer-row">
        <span class="retailer-name">Amazon</span>
        <span class="retailer-price">$1,076</span>
        <a href="#" class="retailer-buy">Buy at Amazon</a>
      </div>
      <div class="retailer-row">
        <span class="retailer-name">Wayfair</span>
        <span class="retailer-price">$1,169</span>
        <a href="#" class="retailer-buy">Buy at Wayfair</a>
      </div>
      <div class="retailer-row">
        <span class="retailer-name">Faucetdirect</span>
        <span class="retailer-price">$1,166</span>
        <a href="#" class="retailer-buy">Buy at Faucetdirect</a>
      </div>
    </div>

    <!-- Review text -->
    <p>Kohler's Underscore Soaking Alcove Bathtub has a sleek, contemporary design...</p>
    <p>Made from durable acrylic, it's not only customizable to your personal style...</p>

    <!-- Specs line -->
    <p class="product-specs">
      <span>Dimensions: 60 × 32 × 22 in</span>
      <span>Material: Fiberglass</span>
      <span>Type: Alcove</span>
    </p>
  </div>

  <!-- "Other [type]s We Like" sub-list -->
  <div class="other-picks">
    <h4>Other Alcove Bathtubs We Like</h4>
    <ul>
      <li><a href="#">Swiss Madison 60 in. Acrylic Rectangular Alcove Bathtub</a></li>
      <li><a href="#">MAAX New Town Acrylic Alcove Soaking Bathtub — $748 at Home Depot</a></li>
      <li><a href="#">Kingston Brass Aqua Eden Acrylic Alcove Tub</a></li>
    </ul>
  </div>
</section>
```

```css
.product-entry {
  margin: var(--sp-5) 0 var(--sp-7);
}
.product-image-wrap {
  position: relative;
  aspect-ratio: 4/3;
  background: #F8F8F6;
  border-radius: var(--r-lg);
  overflow: hidden;
  margin-bottom: var(--sp-5);
}
.product-image-wrap img {
  object-fit: contain;
  padding: var(--sp-4);
}
.tested-badge {
  position: absolute;
  top: var(--sp-3); right: var(--sp-3);
  background: var(--c-tint);
  color: var(--c-accent);
  font-size: var(--fs-caption);
  font-weight: 600;
  padding: 4px 8px;
  border-radius: var(--r-sm);
  display: flex;
  align-items: center;
  gap: 4px;
}
.retailer-block {
  border: 1px solid var(--c-border);
  border-radius: var(--r-md);
  overflow: hidden;
  margin-bottom: var(--sp-5);
}
.product-specs {
  font-size: var(--fs-caption);
  color: var(--c-dust);
  display: flex;
  flex-wrap: wrap;
  gap: var(--sp-3);
  margin-top: var(--sp-4);
}
.product-specs span::before { content: ""; }
.product-specs span + span::before {
  content: " · ";
  color: var(--c-border);
}
.other-picks {
  background: var(--c-elevated);
  border-radius: var(--r-md);
  padding: var(--sp-4);
  margin-top: var(--sp-4);
}
.other-picks h4 {
  font-family: var(--font-ui);
  font-size: var(--fs-h6);
  margin-bottom: var(--sp-3);
}
.other-picks li {
  font-size: var(--fs-body-sm);
  padding: 4px 0;
  list-style: disc;
  margin-left: var(--sp-5);
}
```

---

### Zone 8 — "Why Trust [Publication]" Block

```html
<section class="why-trust" id="why-trust-us">
  <div class="why-trust-inner">
    <h2>Why Trust Hearth & Home?</h2>
    <div class="why-trust-editor">
      <img src="..." alt="Sarah Mitchell" class="why-trust-avatar" />
      <div>
        <p class="why-trust-bio">
          Sarah Mitchell, Senior Home Editor, spent 8 weeks testing 12 bathtubs
          across three real bathrooms, evaluating ease of installation, cleaning ease,
          soaking depth, and long-term surface durability.
        </p>
      </div>
    </div>
    <div class="why-trust-experts">
      <h3>Our Experts</h3>
      <ul>
        <li>
          <!-- checkmark SVG -->
          <strong>Becky Morgan</strong> — Interior Designer & Project Manager, Sasha Marie Interiors
        </li>
        <li>
          <!-- checkmark SVG -->
          <strong>James Hart</strong> — Licensed Plumber, 15 years experience
        </li>
      </ul>
    </div>
  </div>
</section>
```

```css
.why-trust {
  background: var(--c-elevated);
  border-radius: var(--r-xl);
  padding: var(--sp-6);
  margin: var(--sp-8) 0;
}
.why-trust-editor {
  display: flex;
  gap: var(--sp-4);
  align-items: flex-start;
  margin: var(--sp-4) 0;
}
.why-trust-avatar {
  width: 56px; height: 56px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
}
.why-trust-experts h3 {
  font-family: var(--font-ui);
  font-size: var(--fs-h6);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--sp-3);
}
.why-trust-experts li {
  display: flex;
  align-items: flex-start;
  gap: var(--sp-2);
  font-size: var(--fs-body);
  padding: var(--sp-2) 0;
  border-bottom: 1px solid var(--c-border);
}
```

---

## TYPE C — ROOM INSPIRATION / EDITORIAL ARTICLE

### Zone Map

```
┌──────────────────────────────────────────────────────────────┐
│  READING PROGRESS BAR                                        │
├──────────────────────────────────────────────────────────────┤
│  ZONE 1 — MEGA MENU NAV                                      │
├──────────────────────────────────────────────────────────────┤
│  ZONE 2 — PRE-ARTICLE BAR (breadcrumb + disclosure)          │
├──────────────────────────────────────────────────────────────┤
│  ZONE 3 — ARTICLE HEADER                                     │
│  Category tag · H1 · Deck · Style tags · Author + Reviewer  │
├──────────────────────────────────────────────────────────────┤
│  ZONE 4 — HERO IMAGE + INTRO (optional 2-col on desktop)     │
│  ┌──────────────────────┬──────────────────────┐            │
│  │  HERO IMAGE (3:2)    │  INTRO PARAGRAPH     │            │
│  └──────────────────────┴──────────────────────┘            │
├──────────────────────────────────────────────────────────────┤
│  ZONE 5 — "IN THIS ARTICLE" JUMP BOX                         │
├──────────────────────────────────────────────────────────────┤
│  ZONE 6 — ARTICLE BODY (720px column)                        │
│  Key Takeaways box                                           │
│  H2 sections — atmospheric, inspirational writing            │
│  Inline Room Inspiration images (3:2, full column)           │
│  Style tags inline: [Modern] [Coastal] [Living Room]         │
│  Pull quotes (large serif italic)                            │
│  "Shop the Look" inline widget (4 product compact cards)     │
├──────────────────────────────────────────────────────────────┤
│  ZONE 7 — "SHOP THE LOOK" FULL SECTION                       │
│  4-col product grid, "Products featured in this article"     │
├──────────────────────────────────────────────────────────────┤
│  ZONE 8 — DUAL AUTHOR BLOCK                                  │
│  Writer card + Expert Reviewer card (side by side)           │
├──────────────────────────────────────────────────────────────┤
│  ZONE 9 — RELATED ARTICLES                                   │
│  "You Might Also Like" — 3-col Article Standard card grid    │
├──────────────────────────────────────────────────────────────┤
│  ZONE 10 — VIDEO STRIP                                       │
│  "Watch & Be Inspired" — horizontal scroll video thumbnails  │
├──────────────────────────────────────────────────────────────┤
│  ZONE 11 — NEWSLETTER CTA                                    │
├──────────────────────────────────────────────────────────────┤
│  ZONE 12 — MEGA FOOTER                                       │
└──────────────────────────────────────────────────────────────┘
```

---

### Zone 3 — Article Header (Type C)

```html
<header class="article-header">
  <span class="category-tag">Interiors</span>

  <h1>10 Small Living Room Ideas That Make Any Space Feel Bigger</h1>

  <p class="article-deck">
    Interior designers share their favourite tricks for making compact rooms feel
    spacious, stylish, and supremely comfortable — without moving walls.
  </p>

  <!-- Style tags -->
  <div class="style-meta">
    <span class="style-meta-label">Style:</span>
    <a href="#" class="style-tag">Minimalist</a>
    <a href="#" class="style-tag">Scandinavian</a>
    <span class="style-meta-divider">·</span>
    <span class="style-meta-label">Room:</span>
    <a href="#" class="style-tag">Living Room</a>
    <span class="style-meta-divider">·</span>
    <span class="style-meta-label">Budget:</span>
    <span class="style-tag">$$</span>
  </div>

  <!-- Author + reviewer -->
  <div class="article-byline">
    <img src="..." alt="Amanda Garrity" class="byline-avatar" />
    <div>
      <span class="byline-name">Amanda Garrity</span>
      <span class="byline-role">Senior Home Editor</span>
    </div>
    <span class="byline-sep">·</span>
    <span class="byline-reviewed">
      Expert reviewed by
      <strong>James Foster</strong>, Interior Designer
    </span>
    <span class="byline-sep">·</span>
    <span class="byline-date">June 5, 2026</span>
    <span class="byline-sep">·</span>
    <span class="byline-read">10 min read</span>
  </div>

  <!-- Social share -->
  <div class="share-bar">...</div>
</header>
```

---

### Zone 4 — Hero Image + Intro (Type C)

```html
<!-- Two-column on desktop: image left, intro right -->
<div class="article-hero-split">
  <div class="hero-image-wrap">
    <img src="..." alt="..." loading="lazy" />
    <p class="hero-caption">Photography: Tom Meadows / Stylist: Kate Hall</p>
  </div>
  <div class="hero-intro">
    <p>Small living rooms are having a moment. In an era of apartment living
    and tiny homes, maximising space without sacrificing style has become
    something of a design art form...</p>
  </div>
</div>
```

```css
.article-hero-split {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-6);
  margin: var(--sp-6) 0;
}
@media (min-width: 769px) {
  .article-hero-split {
    grid-template-columns: 3fr 2fr;
    align-items: start;
  }
}
.hero-image-wrap { aspect-ratio: 3/2; border-radius: var(--r-lg); overflow: hidden; }
.hero-intro {
  font-family: var(--font-ui);
  font-size: var(--fs-body-lg);
  line-height: var(--lh-relaxed);
  color: var(--c-ink);
}
```

---

### Zone 6 — Article Body Elements (Type C)

**Pull quote:**
```html
<blockquote class="pull-quote">
  "The most transformative thing you can do in a small room is remove what
  doesn't earn its place. Every single piece should do two jobs."
  <cite>— James Foster, Interior Designer</cite>
</blockquote>
```
```css
.pull-quote {
  font-family: var(--font-display);
  font-size: var(--fs-h3);
  font-style: italic;
  line-height: var(--lh-snug);
  color: var(--c-ink);
  border-left: 4px solid var(--c-accent);
  padding: var(--sp-4) var(--sp-5);
  margin: var(--sp-7) 0;
}
.pull-quote cite {
  display: block;
  font-family: var(--font-ui);
  font-size: var(--fs-body-sm);
  font-style: normal;
  color: var(--c-slate);
  margin-top: var(--sp-3);
}
```

**Inline "Shop the Look" widget:**
```html
<div class="inline-shop-the-look">
  <h3>Shop This Look</h3>
  <div class="shop-grid-inline">
    <!-- 4× Product Compact cards -->
  </div>
</div>
```

---

### Zone 7 — "Shop the Look" Full Section

```html
<section class="shop-the-look">
  <div class="container">
    <div class="section-header">
      <div>
        <h2>Shop the Look</h2>
        <p>Products featured in this article</p>
      </div>
    </div>
    <div class="cards-grid cards-grid--4col">
      <!-- 4–8× Product Compact cards -->
    </div>
  </div>
</section>
```

---

### Zone 8 — Dual Author Block

```html
<section class="dual-author">
  <div class="dual-author-grid">
    <div class="author-card">
      <span class="author-role-label">Written By</span>
      <img src="..." alt="Amanda Garrity" />
      <h3>Amanda Garrity</h3>
      <p class="author-title">Senior Home Editor</p>
      <p class="author-bio">Amanda joined Hearth & Home with 7 years of experience
      covering interior design and home improvement. She specialises in small-space
      solutions and budget-friendly makeovers.</p>
      <div class="author-socials"><!-- X + Pinterest SVG icons --></div>
    </div>
    <div class="author-card">
      <span class="author-role-label">Expert Reviewed By</span>
      <img src="..." alt="James Foster" />
      <h3>James Foster</h3>
      <p class="author-title">Interior Designer, Foster & Co.</p>
      <p class="author-bio">James is a certified interior designer with 15 years
      of residential experience. He regularly contributes expert commentary on
      spatial design and furniture layout.</p>
      <div class="author-socials"><!-- LinkedIn SVG icon --></div>
    </div>
  </div>
</section>
```

```css
.dual-author { padding: var(--sp-8) 0; background: var(--c-elevated); }
.dual-author-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-5);
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 0 var(--sp-4);
}
@media (min-width: 769px) {
  .dual-author-grid { grid-template-columns: 1fr 1fr; padding: 0 var(--sp-5); }
}
.author-card {
  background: var(--c-surface);
  border-radius: var(--r-lg);
  padding: var(--sp-5);
  border: 1px solid var(--c-border);
}
.author-role-label {
  font-size: var(--fs-caption);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--c-dust);
  display: block;
  margin-bottom: var(--sp-3);
}
.author-card img {
  width: 56px; height: 56px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: var(--sp-3);
}
.author-card h3 {
  font-family: var(--font-ui);
  font-size: var(--fs-h5);
  font-weight: 700;
}
.author-title {
  font-size: var(--fs-body-sm);
  color: var(--c-accent);
  margin: 4px 0 var(--sp-3);
}
.author-bio {
  font-size: var(--fs-body);
  color: var(--c-slate);
  line-height: var(--lh-relaxed);
}
```

---

## SHARED RULES ACROSS ALL TYPES

### Article body typography
```css
.article-body {
  max-width: 720px;
  margin: 0 auto;
}
.article-body p {
  font-size: var(--fs-body-lg);   /* 18px */
  line-height: var(--lh-loose);   /* 1.7 */
  margin-bottom: var(--sp-5);
  color: var(--c-ink);
}
.article-body h2 {
  font-family: var(--font-display);
  font-size: var(--fs-h2);
  line-height: var(--lh-snug);
  margin: var(--sp-8) 0 var(--sp-4);
  color: var(--c-ink);
}
.article-body h3 {
  font-family: var(--font-ui);    /* H3 in article body = UI font (sans-serif) */
  font-size: var(--fs-h3);
  font-weight: 600;
  margin: var(--sp-6) 0 var(--sp-3);
}
.article-body ul, .article-body ol {
  padding-left: var(--sp-6);
  margin-bottom: var(--sp-5);
}
.article-body li {
  font-size: var(--fs-body-lg);
  line-height: var(--lh-relaxed);
  margin-bottom: var(--sp-2);
}
```

### Zone layout wrapper (all types)
```css
.article-page-wrapper {
  padding-top: var(--nav-h);
}
.article-content-area {
  max-width: 1280px;
  margin: 0 auto;
  padding: var(--sp-7) var(--sp-4);
}
@media (min-width: 769px) {
  .article-content-area { padding: var(--sp-8) var(--sp-5); }
}
```

---

*Home & Garden Article Page Spec v1.1 — FROZEN*
*Three types: Type A (How-To) · Type B (Best-Of) · Type C (Inspiration)*
*Depends on: base-design-system.md + home-garden-design-system.md*
