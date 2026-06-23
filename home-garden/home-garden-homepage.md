# Home & Garden — Homepage Layout Spec v1.1 — FROZEN
## Editorial / Home & Garden Publishing

> **Canonical source:** `.cursor/rules/home-garden-vertical.mdc`
> **Depends on:** `base-design-system.md` + `home-garden-design-system.md`
> **Synced:** June 2026
> Apply the font pairing, palette, nav, and cards defined in those files first.
> Reading progress bar: NOT on homepage (article.html only).

---

## HOMEPAGE SECTION ORDER

```
1.  NAV               sticky mega menu, 56px mobile / 108px desktop
                      tabs: Interiors · Garden · DIY Projects · Kitchen · Cleaning · Organisation · Shop
                      Right: Subscribe CTA

2.  AD SLOT           leaderboard 728×90 desktop / 320×50 mobile

3.  HERO              Magazine grid layout (preferred):
                      1 large Article Feature card (left, ~60% width)
                      + 4 smaller Article Standard cards (right, 2×2 grid)
                      OR pick from Hero Variants 3–5
                      bg: var(--c-surface) #FFFFFF

4.  TRUST BAR         "We Test Products So You Don't Have To" stats block
                      3 stat boxes: [10,000+] products tested · [500+] expert contributors · [Real Homes] environments tested
                      Numbers: var(--font-mono), var(--fs-data-lg)
                      bg: var(--c-tint)

5.  EDITORS' PICKS    Section header: "Editors' Picks" + "See all →"
                      Ranked "Best of" list OR feature + 3 editorial cards (NO Buy CTAs on homepage)
                      Link each item to article.html product review — "Read Review →" only
                      bg: var(--c-surface) #FFFFFF

6.  CATEGORY ROW 1    Section: "Interiors"  + "See all →"
                      3-col Article Standard card grid
                      Article card headlines: var(--font-display) — magazine card rule
                      bg: #FAFAF8

7.  SHOP THE LOOK     Section header: "Shop the Look"
                      Sub-header: "Curated by our editors"
                      Room Inspiration cards OR overlay pin markers + editorial links (NO Buy CTAs)
                      bg: var(--c-tint)

8.  EDITORIAL FEATURE Full-width feature — atmospheric image + headline + excerpt + CTA
                      Pick from EDITORIAL CARDS variant 3, 4, or 5
                      bg: #FAFAF8

9.  CATEGORY ROW 2    Section: "Garden"  + "See all →"
                      3-col Article Standard card grid OR mixed grid variant
                      bg: var(--c-surface) #FFFFFF

10. EXPERT STRIP      Section header: "Meet Our Experts"
                      5–6 contributor cards, horizontal scroll mobile → 5-col desktop
                      Each card: 72px circular photo + name + credential + short bio (2 sentences)
                      bg: var(--c-tint)

11. SEASONAL SPOTLIGHT Section header: "[Season] Projects" (e.g. "Summer Garden Projects")
                       Sub-header: "Fresh ideas for right now"
                       3 Article Standard cards with seasonal-content filter
                       bg: var(--c-tint)

12. CATEGORY ROW 3    Section: "DIY Projects"  + "See all →"
                      3-col Article Standard card grid
                      bg: var(--c-surface) #FFFFFF

13. VIDEO STRIP       Section header: "Watch & Be Inspired"
                      Horizontal scroll, 5–6 video thumbnail cards (16:9 + play icon)
                      bg: #FAFAF8

14. NEWSLETTER        Full-width email capture interstitial
                      bg: var(--c-tint) OR var(--c-elevated) — NEVER dark
                      Pick from Newsletter Variants 3–5

15. CATEGORY ROW 4    Section: "Cleaning"  + "See all →"
                      3-col Article Standard card grid
                      bg: var(--c-surface) #FFFFFF

16. RECIRC            Style tag cloud OR ranked list
                      bg: #FAFAF8

17. FOOTER            Multi-column: logo + 5-col category links + newsletter mini + legal bar
                      bg: #FFFFFF or var(--c-tint) — no Advertiser Disclosure in legal bar
```

---

## SECTION BACKGROUND SEQUENCE (max 3 values — FROZEN)

Only three backgrounds per page: `#FAFAF8` · `#FFFFFF` · `var(--c-tint)`. Alternate adjacent sections. Never `#F4F4F1` as section bg.

```
Nav:                 #FFFFFF (sticky)
Ad slot:             #FAFAF8
Hero:                #FFFFFF
Trust bar:           var(--c-tint)
Editors' Picks:      #FFFFFF
Category Row 1:      #FAFAF8
Shop the Look:       var(--c-tint)
Editorial Feature:   #FFFFFF
Category Row 2:      #FAFAF8
Expert Strip:        var(--c-tint)
Seasonal Spotlight:  #FFFFFF
Category Row 3:      #FAFAF8
Video Strip:         #FFFFFF
Newsletter:          var(--c-tint)
Category Row 4:      #FAFAF8
Recirc:              #FFFFFF
Footer:              var(--c-tint) or #FFFFFF
```

---

## ZONE DETAILS

### Zone 1 — NAV
See `home-garden-design-system.md` Section 1. Reuse exact same HTML and CSS across all three pages.

---

### Zone 2 — AD SLOT

```html
<!-- Leaderboard ad — desktop only -->
<div class="ad-slot ad-leaderboard">
  <div style="width:728px; height:90px; background:var(--c-elevated); ...">Ad</div>
</div>
<!-- Mobile banner -->
<div class="ad-slot ad-mobile-banner">
  <div style="width:320px; height:50px; ...">Ad</div>
</div>
```

```css
.ad-leaderboard { display: none; }
.ad-mobile-banner { display: flex; justify-content: center; }
@media (min-width: 769px) {
  .ad-leaderboard { display: flex; justify-content: center; }
  .ad-mobile-banner { display: none; }
}
```

---

### Zone 3 — HERO

**Magazine grid (default — preferred):**

```
DESKTOP:
┌────────────────────────────────────┬────────────────┐
│                                    │  Card 2        │
│  ARTICLE FEATURE (3B)              │  (Standard)    │
│  Large left column ~60%            ├────────────────┤
│  3:2 image with overlay            │  Card 3        │
│  serif H2 headline                 │  (Standard)    │
│                                    ├────────────────┤
├────────────────────────────────────┤  Card 4        │
│  Card 5 (Standard, small)          │  (Standard)    │
└────────────────────────────────────┴────────────────┘

MOBILE: single column, all 5 cards stacked
```

**Hero section CSS pattern:**

```css
.hero-magazine-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-5);
  padding: var(--sp-7) 0;
}
@media (min-width: 769px) {
  .hero-magazine-grid {
    grid-template-columns: 3fr 2fr;
    grid-template-rows: auto;
    padding: var(--sp-8) 0;
  }
  .hero-feature { grid-row: 1 / 3; }
  .hero-side-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--sp-4);
  }
}
```

---

### Zone 4 — TRUST BAR

```html
<section class="trust-bar">
  <div class="container">
    <p class="trust-bar__headline">We Test Products So You Don't Have To</p>
    <div class="trust-bar__stats">
      <div class="stat">
        <span class="stat-number">10,000+</span>
        <span class="stat-label">products tested</span>
      </div>
      <div class="stat">
        <span class="stat-number">500+</span>
        <span class="stat-label">expert contributors</span>
      </div>
      <div class="stat">
        <span class="stat-number">15</span>
        <span class="stat-label">years of real-home testing</span>
      </div>
    </div>
  </div>
</section>
```

```css
.trust-bar { background: var(--c-tint); padding: var(--sp-6) 0; text-align: center; }
.trust-bar__headline {
  font-family: var(--font-display);
  font-size: var(--fs-h3);
  color: var(--c-ink);
  margin-bottom: var(--sp-5);
}
.trust-bar__stats { display: flex; justify-content: center; gap: var(--sp-8); flex-wrap: wrap; }
.stat-number {
  display: block;
  font-family: var(--font-mono);
  font-size: var(--fs-data-lg);
  color: var(--c-accent);
  line-height: var(--lh-data);
}
.stat-label {
  display: block;
  font-size: var(--fs-body-sm);
  color: var(--c-slate);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
```

---

### Zone 5 — EDITORS' PICKS

```
Section header left: "Editors' Picks"
Section sub-header: "Independently tested by our in-home team"
"See all →" link: right-aligned, 14px, var(--c-accent)
Ranked list (#1–#5) OR feature card + 3 editorial article cards — NO Buy CTAs
Each item: tested badge + "Best [type]" label + product name + mono price + "Read Review →" link to article
```

---

### Zone 6, 9, 12, 15 — CATEGORY ROWS

Pattern for all category rows:

```html
<section class="category-row">
  <div class="container">
    <div class="section-header">
      <div>
        <h2 class="section-title">Interiors</h2>
        <p class="section-sub">Design ideas for every room in your home</p>
      </div>
      <a href="#" class="see-all-link">See all Interiors →</a>
    </div>
    <div class="cards-grid cards-grid--3col">
      <!-- 3× Article Standard cards -->
    </div>
  </div>
</section>
```

```css
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: var(--sp-6);
}
.section-title {
  font-family: var(--font-display);
  font-size: var(--fs-h2);
  color: var(--c-ink);
}
.section-sub {
  font-size: var(--fs-body);
  color: var(--c-slate);
  margin-top: 4px;
}
.see-all-link {
  font-size: var(--fs-body-sm);
  color: var(--c-accent);
  flex-shrink: 0;
}
.cards-grid--3col {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-5);
}
@media (min-width: 640px) {
  .cards-grid--3col { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 1024px) {
  .cards-grid--3col { grid-template-columns: 1fr 1fr 1fr; }
}
```

---

### Zone 7 — SHOP THE LOOK

```
Section header: "Shop the Look"
Sub-header: "Curated by our editors — rooms we love"
Room Inspiration cards (3:2 images + style tags) OR overlay pin layout with editorial article links
NO "Buy Now" / "View at [retailer]" CTAs on homepage
```

```css
.cards-grid--4col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--sp-5);
}
@media (min-width: 1024px) {
  .cards-grid--4col { grid-template-columns: repeat(4, 1fr); }
}
```

---

### Zone 10 — EXPERT STRIP

```
Section header: "Meet Our Experts"
5–6 expert cards, horizontal scroll mobile → row on desktop
Each card (160px wide): 72px circular avatar + name + credential + 1-line role label
```

```css
.expert-strip-scroll {
  display: flex;
  gap: var(--sp-5);
  overflow-x: auto;
  scrollbar-width: none;
  padding-bottom: var(--sp-2);
}
.expert-card {
  flex-shrink: 0;
  width: 160px;
  text-align: center;
}
.expert-avatar {
  width: 72px; height: 72px;
  border-radius: 50%;
  object-fit: cover;
  margin: 0 auto var(--sp-3);
}
.expert-name {
  font-family: var(--font-ui);
  font-size: var(--fs-body-sm);
  font-weight: 700;
  color: var(--c-ink);
}
.expert-role {
  font-size: var(--fs-caption);
  color: var(--c-dust);
  margin-top: 2px;
}
```

---

### Zone 11 — SEASONAL SPOTLIGHT

```
Section header: "[Current Season] Projects"  (e.g. "Summer Garden Projects")
Sub-header: "Fresh ideas for right now"
Background: var(--c-tint) — warm tinted, never dark
3 Article Standard cards — seasonal theme
Small "Season:" tag above section header
```

```css
.seasonal-spotlight { background: var(--c-tint); padding: var(--sp-7) 0; }
@media (min-width: 769px) { .seasonal-spotlight { padding: var(--sp-8) 0; } }
.season-label {
  font-size: var(--fs-caption);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--c-accent);
  margin-bottom: var(--sp-2);
}
```

---

### Zone 13 — VIDEO STRIP

```
Section header: "Watch & Be Inspired"
Sub-header: "Tutorials, room tours, and garden guides"
Horizontal scroll strip of 5–6 video thumbnail cards
Each: 16:9 image + play icon overlay (48px circle, white bg, 0.9 opacity) + title + duration
```

```css
.video-strip-scroll {
  display: flex;
  gap: var(--sp-5);
  overflow-x: auto;
  scrollbar-width: none;
}
.video-card {
  flex-shrink: 0;
  width: 280px;
}
.video-thumb {
  position: relative;
  aspect-ratio: 16/9;
  border-radius: var(--r-lg);
  overflow: hidden;
}
.video-play-icon {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 48px; height: 48px;
  background: rgba(255,255,255,0.9);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.video-title {
  font-family: var(--font-ui);
  font-size: var(--fs-body);
  font-weight: 600;
  color: var(--c-ink);
  margin-top: var(--sp-3);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

---

### Zone 14 — NEWSLETTER

```
Background: var(--c-tint) — NEVER dark
Pick from Newsletter Variants 3, 4, or 5
Typical structure: headline + 2–3 benefit bullets + email input + "Subscribe" CTA
Social proof: "Join 2.1M home enthusiasts"
```

```css
.newsletter-section { background: var(--c-tint); padding: var(--sp-8) 0; }
.newsletter-inner { max-width: 600px; margin: 0 auto; text-align: center; }
.newsletter-headline {
  font-family: var(--font-display);
  font-size: var(--fs-h2);
  color: var(--c-ink);
  margin-bottom: var(--sp-4);
}
.newsletter-form {
  display: flex;
  gap: var(--sp-3);
  margin-top: var(--sp-5);
  flex-wrap: wrap;
}
.newsletter-input {
  flex: 1;
  min-width: 200px;
  height: 48px;
  border: 1.5px solid var(--c-border);
  border-radius: var(--r-md);
  padding: 0 var(--sp-4);
  font-size: var(--fs-body);
  font-family: var(--font-ui);
}
.newsletter-input:focus {
  outline: none;
  border-color: var(--c-accent);
}
```

---

### Zone 16 — RECIRC

**Option A: Style tag cloud (preferred)**
```
DISCOVER BY STYLE:
[Modern] [Scandinavian] [Coastal] [Rustic] [Maximalist] [Minimalist] [Industrial] [Boho] [Farmhouse] [Japandi]
```

**Option B: Ranked list**
```
Most popular this week:
#1 How to Clean Grout Without Scrubbing — 124K reads
#2 The 12 Best Robot Vacuums — 98K reads
...
```

---

### Zone 17 — FOOTER

```
DESKTOP (5 columns):
┌──────┬───────────┬──────────┬──────────┬───────────────┐
│ Logo │ Interiors │ Garden   │ DIY      │ Company       │
│      │ Living    │ Flowers  │ Painting │ About Us      │
│ Sub  │ Rooms     │ Veg Grdn │ Storage  │ Contact       │
│ CTA  │ Bedrooms  │ Lawn     │ Lighting │ Privacy       │
│      │ Bathrooms │ Outdoor  │ Projects │ Terms         │
└──────┴───────────┴──────────┴──────────┴───────────────┘
Legal bar: © 2026 Hearth & Home · Privacy Policy · Accessibility · Do Not Sell My Info

MOBILE: logo + accordion nav + legal
```

---

## RESPONSIVE GRID RULES

| Breakpoint | Category rows | Editors' Picks | Shop the Look |
|---|---|---|---|
| Mobile (< 640px) | 1 column | 1 column | 2 column |
| Tablet (640–1023px) | 2 columns | 2 columns | 2 columns |
| Desktop (1024px+) | 3 columns | 4 columns | 4 columns |

---

*Home & Garden Homepage Spec v1.1 — FROZEN*
*Depends on: base-design-system.md + home-garden-design-system.md*
