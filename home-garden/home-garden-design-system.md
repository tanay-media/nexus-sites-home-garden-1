# Home & Garden — Complete Design System v1.1 — FROZEN

> **Canonical source:** `.cursor/rules/home-garden-vertical.mdc` (always applied in Cursor).
> **Read `base-design-system.md` first.** This file adds H&G-specific rules on top of the base.
> **Synced:** June 2026 — do not edit without updating `.mdc` and all page specs in the same batch.
> Reference sites: Good Housekeeping, The Spruce, Better Homes & Gardens, Real Simple, House Beautiful, Apartment Therapy
> Tone: Inspiring, practical, aspirational but achievable. "Real homes, real projects."
>
> Page layout specs are in separate files:
> `home-garden-homepage.md` · `home-garden-article-page.md` · `home-garden-category-page.md`

---

## DESIGN PHILOSOPHY

Premium editorial home publisher. Visual language borrows from luxury print media — the warmth of a well-produced home magazine while feeling native to the modern web.

**Four governing principles:**
1. **Image is the product** — Photography is not supporting content; it IS the content. Every layout is built to showcase room, garden, and product photography.
2. **Serif carries the warmth** — Serif display fonts on headlines (H1, H2, and card headlines) create the magazine-editorial feel of Real Simple, BHG, and Good Housekeeping. **Serif weight ≤ 600 always.**
3. **Practical meets aspirational** — Content should feel achievable, not intimidating. Editorial trust copy in body content — never disclosure bars.
4. **Light, airy, and spacious** — Generous whitespace. Max 3 section backgrounds per page. Never dark for dark's sake.

---

## FROZEN RULES — FONTS, COLOURS, NEVER (synced with `.mdc`)

### Approved fonts
**Serif display (H1, H2, card H3 only):** Fraunces · Source Serif 4 · DM Serif Text · Noto Serif Display · Playfair Display · Barlow Condensed · Oswald · Noto Serif · Merriweather · Lora
**Sans UI/body:** Manrope · DM Sans · Instrument Sans · Noto Sans · Lato · Nunito · Rubik · Work Sans · Quicksand · Barlow · Plus Jakarta Sans · Nunito Sans
**Mono (prices/measurements):** JetBrains Mono
**Banned:** Inter · Georgia · Instrument Serif · Bricolage Grotesque · Outfit · Hanken Grotesk · Space Grotesk · EB Garamond · Spectral · Cormorant Garamond

### Approved accent palettes
Fresh Teal (P10) · Garden Green (P14) · Sky Blue (P18) · Sage (P03) · Rose Pink (P20) · Forest
**Banned accents:** P13 Warm Amber · P19 Burnt Orange · P04 Editorial Red · P11 Slate · all purple/indigo

### Section backgrounds (max 3 per page)
`#FAFAF8` (page) · `#FFFFFF` (surface) · `var(--c-tint)` (one accent tint) — alternate adjacent sections. **Never `#F4F4F1` as section bg.**

### NEVER (frozen)
- No gradients (no linear-gradient, no radial-gradient)
- No Advertiser Disclosure bar or tooltip
- No Trust Signal Bar ("We've been independently researching…" strip)
- No "Buy Now" / "View at [retailer]" CTAs on **homepage** — use editorial article cards or room guide widgets
- No rainbow tag colours — max 2 tag variants: accent pill + neutral
- Tag style locked per theme: Variant A (caps) OR Variant B (pill)

---

## VERTICAL IDENTITY

**What this vertical is:** A premium editorial home & garden publisher covering interior design, DIY projects, garden care, cleaning guides, home organisation, kitchen design, and product recommendations. Content is article + product-heavy. Monetised via affiliate product links, display ads, and home improvement partner advertising.

**Key difference from generic-vertical:** Strong image-led layout (photography is central, not supporting). Product affiliate links are prominent (like auto's lender cards, but for physical products). Three article types with distinct layouts. Seasonal content cycles matter.

**Reference brands:** Good Housekeeping · The Spruce · Better Homes & Gardens · Real Simple · House Beautiful · Apartment Therapy · Gardenista

---

## SECTION 1 — NAV

Two-row mega menu. Identical structure to auto vertical. 108px desktop (44px utility top + 64px tabs bottom). 56px mobile.

```
DESKTOP NAV:
┌─────────────────────────────────────────────────────────────────────┐
│ TOP ROW (44px, bg: --c-elevated #F4F4F1):                            │
│  [Logo / Wordmark]     [Sign In]  [Saved]  [Newsletter]  [Search]   │
├─────────────────────────────────────────────────────────────────────┤
│ BOTTOM ROW (64px, bg: #FFFFFF, border-bottom: 1px #E8E8E4):          │
│  [Interiors][Garden][DIY Projects][Kitchen][Cleaning][Organisation][Shop]  [Subscribe] │
│  ← active tab: color var(--c-ink), 2px underline var(--c-ink) →    │
└─────────────────────────────────────────────────────────────────────┘

MEGA PANEL (on hover each tab):
Full viewport width, #FFFFFF bg, 1280px container.
4–5 column grid: column headings (uppercase 13px) + text links + one featured article card.

Interiors panel:   Living Rooms · Bedrooms · Bathrooms · Kitchens · Home Office · Small Spaces · Hallways
Garden panel:      Flower Gardens · Vegetable Gardens · Container Gardens · Lawn Care · Trees & Shrubs · Outdoor Living
DIY Projects:      Painting & Walls · Furniture & Upcycling · Storage & Shelving · Lighting · Weekend Projects · Tools
Kitchen panel:     Kitchen Design · Appliances · Organisation · Cookware & Bakeware · Small Kitchens
Cleaning panel:    Room-by-Room · Cleaning Products · Tips & Hacks · Deep Cleaning · Laundry
Organisation:      Decluttering · Storage Solutions · Closets & Wardrobes · Pantry & Kitchen · Home Office

MOBILE (56px):
[Hamburger ≡]  [Logo]  [Subscribe]
→ Hamburger opens full-height left drawer: logo, category accordion, search bar, Subscribe CTA.

MOBILE DRAWER JS — MANDATORY (no variants):
  document.querySelectorAll('.drawer-sub').forEach(s => { s.style.maxHeight = '0px'; });
  btn.addEventListener('click', function(e) {
    e.stopPropagation();
    const isOpen = this.getAttribute('aria-expanded') === 'true';
    collapseAllSubs(this);
    this.setAttribute('aria-expanded', isOpen ? 'false' : 'true');
    sub.style.maxHeight = isOpen ? '0px' : sub.scrollHeight + 'px';
  });
  Use aria-controls + getElementById. Never CSS .open class toggle for max-height.
```

---

## SECTION 2 — CARD TYPES

### H&G CARD HEADLINE TYPOGRAPHY RULE (critical override)

The base design system rule states "H3 and below always `var(--font-ui)`." For H&G, this is overridden for editorial cards:

**Editorial article card headlines use `var(--font-display)`** (the serif display font).

This applies to: Article Standard (3A), Article Feature (3B), Room Inspiration Card, Before/After Card, Step-by-Step Card.

This does NOT apply to: Product Review Card (clean sans for product names), Plant/Garden Card, utility callout boxes.

This single rule is the biggest contributor to the premium magazine-card feel seen across The Spruce, Real Simple, and BHG.

---

### Card Type: Article Standard (3A)
*Used in: Homepage category rows, category page grids, article recirc*

```
┌─────────────────────────────────┐
│  [IMAGE — 3:2 ratio]            │
│  [CATEGORY TAG — top-left on   │
│   image, or below image]        │
├─────────────────────────────────┤
│  HEADLINE                       │  ← var(--font-display), 22px, lh-tight, 2-line clamp
│  Excerpt (optional)             │  ← var(--font-ui), 16px, 2-line clamp, c-slate
│  [Avatar 32px] Author · Time   │  ← 13px, c-dust
└─────────────────────────────────┘
Card padding: 24px (image edge-to-edge, text padded below)
Hover: translateY(-2px) + sh-2
Border: 1px solid c-border, radius 12px
```

**CSS rules:**
```css
.card-article-standard .card-headline {
  font-family: var(--font-display);
  font-size: var(--fs-h4);        /* 22px */
  font-weight: 600;               /* serif cap — never 700+ */
  line-height: var(--lh-tight);
  color: var(--c-ink);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.card-article-standard .card-image {
  aspect-ratio: 3/2;
  border-radius: 12px 12px 0 0;
}
.card-article-standard:hover {
  transform: translateY(-2px);
  box-shadow: var(--sh-2);
}
```

---

### Card Type: Article Feature (3B)
*Used in: Homepage hero section left column, category page featured slot*

```
┌──────────────────────────────────────────────────────┐
│  [FULL-BLEED IMAGE — 3:2 or 4:3, fills container]   │
│                                                       │
│  [CATEGORY TAG — top-left overlay, small pill]       │
│                                                       │
│  ░░░░░ SOLID DARK SCRIM (rgba bottom overlay) ░░░░░  │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  ░  HEADLINE (white serif, H2 scale, weight 600) ░   │
│  ░  Excerpt (white, 16px, 2-line clamp)          ░   │
│  ░  [Avatar 32px] Author · Read time             ░   │
└──────────────────────────────────────────────────────┘
Radius: 12px. No border on image-card.
Hover: translateY(-2px) + sh-3
```

---

### Card Type: Room Inspiration Card
*Used in: Homepage shop/inspiration sections, category pages, article inline*

```
┌──────────────────────────────────────┐
│  [IMAGE — 3:2 full-bleed]            │
│  [♡ Save icon — top-right corner]   │
│  [KITCHEN] room tag — bottom-left   │
├──────────────────────────────────────┤
│  Style tags: Modern · Minimalist ·  │  ← small pills, 13px
│              Light Wood Tones       │
└──────────────────────────────────────┘
NO body text, NO author, NO excerpt.
This is purely a visual discovery card. Image drives everything.
Heart icon: 32px circle, white bg, opacity 0.85, top-right of image.
Room tag on image: pill style — bg var(--c-tag-bg) or white/translucent on dark; color var(--c-accent) or #fff.
Style tags below image: same tag style as rest of theme (locked at generation).
Hover: translateY(-2px) + sh-2, heart icon opacity 1.
```

---

### Card Type: Product Review Card
*Used in: Article Type B product entries, homepage Editors' Picks, category "Editors' Tested"*

```
┌────────────────────────────────────────────┐
│  [IMAGE — 4:3, white/neutral bg #F8F8F6]  │
│  [✓ WE TESTED THIS — top-right badge]     │
├────────────────────────────────────────────┤
│  BEST ALCOVE                               │  ← uppercase 13px, c-accent
│  Product Name Here                         │  ← var(--font-ui) bold 18px (NOT display font)
│  ★★★★½  (4.5)  248 reviews               │  ← 13px
│  ─────────────────────────────────────     │
│  Amazon         $1,076  [Buy →]           │  ← 44px row, mono price
│  Wayfair        $1,169  [Buy →]           │
│  Home Depot     $1,247  [Buy →]           │
│  ─────────────────────────────────────     │
│  Dimensions · Material · Type             │  ← 13px spec pills, c-dust
└────────────────────────────────────────────┘
```

**Rules:**
- Product name: `var(--font-ui)` bold — NOT `var(--font-display)`. Product names are functional, not editorial.
- "Best [type]" label: uppercase, 13px, `var(--c-accent)`, letter-spacing 0.05em.
- Price rows: each 44px height, `display: flex; justify-content: space-between; align-items: center`, `border-bottom: 1px solid var(--c-border)`.
- Price: `var(--font-mono)`, `var(--fs-data-sm)`, `var(--c-ink)`.
- "Buy →" button: compact, outline style, `padding: 6px 12px`, `var(--r-sm)`.
- "We Tested This" badge: top-right of image, `var(--c-tint)` bg, checkmark SVG, `var(--fs-caption)`.

---

### Card Type: Before/After Card
*Used in: DIY project articles, homepage spotlights, category page interstitials*

```
MOBILE (stacked):          DESKTOP (side-by-side):
┌──────────────────────┐   ┌───────────┬───────────┐
│ BEFORE               │   │  BEFORE   │   AFTER   │
│ [IMAGE — 3:2]        │   │ [IMAGE]   │  [IMAGE]  │
└──────────────────────┘   └───────────┴───────────┘
┌──────────────────────┐
│ AFTER                │
│ [IMAGE — 3:2]        │
└──────────────────────┘
├──────────────────────┤
│ PROJECT NAME         │  ← var(--font-display), 20px
│ [Clock] 2 days  [$] Est. $350–$500  │  ← mono numbers
│ See the full project →              │
└──────────────────────────────────────┘
```

"Before" / "After" labels: bottom-left of each image, `var(--c-surface)` bg, 8px padding, `var(--fs-caption)`.

---

### Card Type: Plant/Garden Card
*Used in: Garden category pages, plant guides, seasonal content*

```
┌────────────────────┐
│ [IMAGE — 1:1 sq]  │
├────────────────────┤
│ Monstera Deliciosa │  ← var(--font-ui) bold, 18px
│ Monstera deliciosa │  ← italic, 13px, c-dust
│ [☀ Full Sun]       │  ← inline SVG icon + pill
│ [💧 Weekly]        │  ← inline SVG icon + pill (NO emojis — use SVG)
│ [★ Easy]           │  ← inline SVG icon + pill
│ Care Guide →       │  ← 14px, c-accent link
└────────────────────┘
```

Care pills use inline SVG icons. NEVER emojis. Sun icon / Water drop icon / Star/difficulty icon.

---

### Card Type: Step-by-Step Card
*Used in: DIY category pages, homepage DIY section, project article recirc*

```
┌──────────────────────────────────────┐
│ [IMAGE — 16:9]                        │
│ [Step 3 of 8 — top-left badge]       │
├──────────────────────────────────────┤
│ [EASY badge]  [Clock icon] Weekend   │
│ Project Name Here                    │  ← var(--font-display), 20px
│ Est. $150–$200                       │  ← mono
└──────────────────────────────────────┘
```

Difficulty badge uses frozen colors from system tokens.

---

### Card Type: Product Compact (for recirc, "Shop the Look")
*Used in: article pages (Type B/C), category pages — NOT homepage*

```
┌─────────────────────────┐
│ [IMAGE — 4:3, white bg] │
├─────────────────────────┤
│ Product Name            │  ← var(--font-ui) bold, 16px
│ $299.99 at Amazon       │  ← mono price, 14px
│ [Buy Now →]             │  ← compact CTA (article/category ONLY)
└─────────────────────────┘
```

**Homepage rule:** Replace Product Compact + Buy CTA with Room Inspiration cards or editorial article cards linking to guides/reviews.

---

## SECTION 2B — CATEGORY TAG VARIANTS

Two tag styles exist for **new theme generation only**. When generating a fresh site (homepage → article → category), silently pick ONE style for the entire theme and lock it across all three pages.

### Generation rule (~50/50 across runs)
- **~50% of new themes** → Variant B (pill) — light tint fill
- **~50% of new themes** → Variant A (caps) — neutral uppercase, no background
- Pick at homepage generation; reuse the same variant on article.html and category.html.
- **Reference templates** (Home-Garden-1.0 etc.) always use Variant B (pill) — do not mix variants within a shipped template.

### Variant A — Neutral Caps (`.tag` / `.cat-tag`, no modifier)
Plain uppercase label — no background. Editorial, magazine-style.

```css
.tag, .cat-tag {
  display: inline-block; width: fit-content;
  font-family: var(--font-ui); font-size: 0.75rem; font-weight: 700;
  letter-spacing: 0.08em; text-transform: uppercase;
  background: transparent; color: rgba(84, 84, 84, 1);
  padding: 0; border-radius: 0; margin-bottom: 4px;
}
```

### Variant B — Light Tint Pill (default for reference templates)
Soft accent-tint background — category colour without heavy contrast.

```css
.tag, .cat-tag {
  display: inline-block; width: fit-content;
  font-family: var(--font-ui); font-size: 0.75rem; font-weight: 700;
  letter-spacing: 0.08em; text-transform: uppercase;
  background: var(--c-tag-bg); color: var(--c-tag-text);
  padding: 3px 8px; border-radius: var(--r-sm); margin-bottom: var(--sp-2);
}
```

### Overlay exception (both variants)
On **dark image overlays** (feature cards, hero scrims): white/light text — pill may use translucent white bg; caps use `color: #fff` with no gray.

---

## SECTION 3 — UNIQUE H&G WIDGETS

### Widget: "In This Article" Jump Box
*Article Type B and C — appears after article header, before content body*

```css
.in-this-article {
  background: var(--c-elevated);
  border-radius: var(--r-lg);
  padding: var(--sp-5);
  margin-bottom: var(--sp-6);
}
.in-this-article h3 {
  font-family: var(--font-ui);  /* NOT display — functional widget */
  font-size: var(--fs-h6);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--sp-3);
}
.in-this-article a {
  display: block;
  font-family: var(--font-ui);
  font-size: var(--fs-body);
  color: var(--c-accent);
  padding: 4px 0;
  border-bottom: 1px solid var(--c-border-sub);
}
```

---

### Widget: "Top Picks" Quick Reference Strip
*Article Type B only — appears after "In This Article" box, before product review sections*

```
┌──────────────────────────────────────────────────────────────────┐
│ Our Top Picks                                                     │
│ ┌──────────────────────┐  ┌──────────────────────┐              │
│ │ BEST ALCOVE          │  │ BEST FREESTANDING    │              │
│ │ Kohler Underscore    │  │ Vanity Art Bordeaux  │              │
│ │ from $1,076          │  │ from $869            │              │
│ │ Jump to Review ↓     │  │ Jump to Review ↓     │              │
│ └──────────────────────┘  └──────────────────────┘              │
└──────────────────────────────────────────────────────────────────┘
```

- Container: `var(--c-elevated)` bg, `var(--r-lg)` radius, `var(--sp-5)` padding.
- Grid: 2-col mobile (1-col at <480px), auto-fill at larger sizes.
- "BEST [TYPE]" label: uppercase 13px, `var(--c-accent)`, `letter-spacing: 0.05em`.
- Product name: `var(--font-ui)` bold, 16px.
- Price: `var(--font-mono)`, 14px, `var(--c-slate)`.
- "Jump to Review" link: 14px, `var(--c-accent)`, arrow icon SVG inline.

---

### Widget: "Pro Tip" Callout Box
*Article Type A — appears inline within article body*

```css
.callout-pro-tip {
  background: var(--c-tint);
  border-left: 3px solid var(--c-accent);
  border-radius: 0 var(--r-md) var(--r-md) 0;
  padding: var(--sp-4) var(--sp-5);
  margin: var(--sp-6) 0;
  display: flex;
  gap: var(--sp-3);
}
.callout-pro-tip .callout-icon {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  color: var(--c-accent);
}
.callout-pro-tip .callout-label {
  font-family: var(--font-ui);
  font-size: var(--fs-caption);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--c-accent);
  margin-bottom: 4px;
}
.callout-pro-tip p {
  font-size: var(--fs-body);
  color: var(--c-ink);
}
```

Icon: checkmark circle SVG (Heroicons/Lucide `check-circle`).

---

### Widget: "Did You Know?" Callout Box
*Article Type A and C — inline within article body*

Same pattern as Pro Tip but:
- Background: `var(--c-elevated)` (not tinted)
- Border-left: `var(--c-dust)`
- Label color: `var(--c-dust)`
- Icon: information circle SVG (Lucide `info`)

---

### Widget: Materials/Tools List Box
*Article Type A How-To only — appears before Step 1*

```
┌────────────────────────────────────────────┐
│ What You'll Need                            │
│ Materials                Tools              │
│ ☑ Baking soda           ☑ Stiff brush     │
│ ☑ Hydrogen peroxide     ☑ Rubber gloves   │
│ ☑ CLR Foaming Cleaner   ☑ Squeegee        │
│ ☑ Grout sealer                             │
│ Time: 30–60 minutes  Cost: Est. $15–$30   │  ← mono numbers
└────────────────────────────────────────────┘
```

- Background: `var(--c-elevated)`, radius `var(--r-lg)`, padding `var(--sp-5)`.
- Two-column layout on desktop: Materials left, Tools right.
- Checkmark items: checkmark SVG icon + text.
- Time/Cost meta: `var(--font-mono)` for numbers.
- Border: `1px solid var(--c-border)`.

---

### Widget: Multi-Retailer Price Block
*Article Type B — appears within each product review section*

```
┌───────────────────────────────────────────┐
│  Amazon           $1,076   [Buy at Amazon]│  ← 44px row
│  ─────────────────────────────────────── │
│  Wayfair          $1,169   [Buy at Wayfair│  ← 44px row
│  ─────────────────────────────────────── │
│  Home Depot       $1,247  [Buy at HD]     │  ← 44px row
└───────────────────────────────────────────┘
```

```css
.retailer-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 44px;
  padding: 0 0;
  border-bottom: 1px solid var(--c-border);
  gap: var(--sp-3);
}
.retailer-name {
  font-family: var(--font-ui);
  font-size: var(--fs-body);
  color: var(--c-slate);
  flex: 1;
}
.retailer-price {
  font-family: var(--font-mono);
  font-size: var(--fs-data-sm);
  color: var(--c-ink);
  font-weight: 500;
}
.retailer-buy {
  font-size: var(--fs-caption);
  padding: 6px 12px;
  border: 1.5px solid var(--c-border);
  border-radius: var(--r-sm);
  color: var(--c-ink);
  white-space: nowrap;
}
.retailer-buy:hover {
  border-color: var(--c-accent);
  color: var(--c-accent);
}
```

---

### Widget: "Why Trust [Publication]" Block
*Article Type B — appears after product reviews, before recirc*

```
┌──────────────────────────────────────────────────────────────────┐
│ Why Trust Hearth & Home?                                          │
│ [Editor photo 56px] Sarah Mitchell tested 12 bathtubs in         │
│  real bathrooms over 8 weeks, evaluating ease of installation,   │
│  cleaning, comfort, and long-term durability.                    │
│                                                                   │
│ Our Experts:                                                      │
│ • Becky Morgan — Interior Designer, Sasha Marie Interiors        │
│ • James Hart — Licensed Plumber, 15 years experience            │
└──────────────────────────────────────────────────────────────────┘
```

- Background: `var(--c-elevated)`, radius `var(--r-lg)`, padding `var(--sp-6)`.
- Editor photo: 56px circular.
- "Our Experts" list: SVG checkmark icon per item, 16px.

---

### Widget: Dual Author Block
*Article Type C and Guide articles — at article end*

```
┌──────────────────────────┐  ┌──────────────────────────┐
│  [Photo 56px]            │  │  [Photo 56px]            │
│  Amanda Garrity          │  │  Dr. Jane Foster         │
│  Senior Home Editor      │  │  Interior Design Expert  │
│  7+ years experience...  │  │  15 years experience...  │
│  [X icon] [LinkedIn]    │  │  [X icon] [LinkedIn]    │
└──────────────────────────┘  └──────────────────────────┘
  WRITTEN BY                    EXPERT REVIEWED BY
```

- Two cards side by side on desktop, stacked on mobile.
- Role label: uppercase 13px, `var(--c-dust)`.
- Name: `var(--font-ui)` bold, 18px.
- Bio: 16px, 2–3 sentences, `var(--c-slate)`.

---

### Widget: Style Filter Bar
*Category pages — appears after hero, before article grid*

```
All ─ Modern ─ Scandinavian ─ Coastal ─ Rustic ─ Maximalist ─ Minimalist ─ Industrial ─ Boho ─ Farmhouse
```

```css
.style-filter-bar {
  display: flex;
  gap: var(--sp-2);
  overflow-x: auto;
  scrollbar-width: none;
  padding-bottom: var(--sp-2);
}
.filter-pill {
  flex-shrink: 0;
  padding: 8px 16px;
  border-radius: var(--r-pill);
  font-size: var(--fs-body-sm);
  font-family: var(--font-ui);
  border: 1.5px solid var(--c-border);
  background: var(--c-surface);
  color: var(--c-slate);
  cursor: pointer;
  transition: all 0.2s var(--ease);
  min-height: 44px;
}
.filter-pill.active,
.filter-pill:hover {
  background: var(--c-accent);
  border-color: var(--c-accent);
  color: #FFFFFF;
}
```

---

### Widget: Room Type Tabs
*Category pages — appears below Style Filter Bar*

```
[Kitchen] [Bathroom] [Bedroom] [Living Room] [Garden] [Outdoor] [Home Office]
```

Same CSS pattern as nav tabs — 2px bottom border on active, `var(--c-accent)` color. Horizontal scroll on mobile.

---

### Widget: Video Thumbnail Card
*Video strips — homepage and category pages*

```
┌──────────────────────────────┐
│  [IMAGE — 16:9]              │
│  [▶ Play icon — centered]    │  ← 48px circle, white bg, 0.9 opacity
└──────────────────────────────┘
│ Video Title Here             │  ← var(--font-ui) bold, 16px, 2-line clamp
│ 5:32 · 12K views            │  ← 13px, c-dust
```

---

## SECTION 4 — SECTION VARIANTS

### "Shop the Look" Section
*Homepage zone 7, article Type C end-of-article*

```
Section header: "Shop the Look"
Sub-header: "Products featured in [Article Name]" or "As curated by our editors"
4-col product compact card grid (image 4:3 white bg + product name + price + Buy button)
Background: var(--c-surface)
```

---

### "Seasonal Spotlight" Section
*Homepage zone 12 — replaces quiz from generic vertical*

Current season: Spring (March–May) · Summer (June–August) · Autumn (September–November) · Winter (December–February)

```
Section header: "Spring Projects" (dynamically named by current season)
Sub-header: "Fresh ideas for the season ahead"
3 editorial article cards with seasonal content
Background: var(--c-tint) — warm, not dark
```

---

### "We Test Products So You Don't Have To" Section
*Homepage trust block*

```
Large centered heading + 3 stat boxes:
[10,000+]  [500+]       [Real Homes]
products   expert       tested
tested     contributors environments
```

Numbers use `var(--font-mono)` in `var(--fs-data-lg)`. Background: `var(--c-elevated)`.

---

## SECTION 5 — IMAGE RULES

| Context | Ratio | Notes |
|---|---|---|
| Hero images (article, homepage) | 16:9 | Full-width, atmospheric |
| Editorial article cards | 3:2 | Featured, inspiring photography |
| Room inspiration cards | 3:2 or 4:3 | Full-bleed, atmospheric interiors |
| Product review cards | 4:3 | White/neutral bg #F8F8F6, object-fit: contain |
| Product compact (shop the look) | 4:3 | White bg, object-fit: contain |
| Plant/garden cards | 1:1 | Square, close-up |
| Before/After cards | 3:2 each | Matched pair |
| Step-by-step progress images | 16:9 | Wide action shots |
| Author/contributor avatars | 1:1 | Circular, 40–72px |
| Video thumbnails | 16:9 | With play icon overlay |

**Product image special rule:** Product images MUST use a white or very light neutral background (#F8F8F6). Never use `object-fit: cover` for products — use `object-fit: contain` with padding. This creates the clean product-photography look of The Spruce and Good Housekeeping.

---

## SECTION 6 — CONTENT PLACEHOLDERS

### Categories
Interiors · Garden · DIY Projects · Kitchen · Cleaning · Organisation · Shop · Outdoor

### Sub-categories
- Interiors: Living Rooms · Bedrooms · Bathrooms · Home Office · Small Spaces
- Garden: Flower Gardens · Vegetable Gardens · Container Gardening · Lawn Care
- DIY Projects: Painting · Storage · Furniture Upcycling · Lighting
- Kitchen: Design · Appliances · Organisation · Small Kitchens
- Cleaning: Bathrooms · Kitchens · Floors · Deep Cleaning
- Organisation: Wardrobes · Pantry · Home Office · Decluttering

### Article headlines by type
**Type A (How-To):**
- "How to Clean Grout Without Scrubbing for Hours"
- "How to Repaint Any Room in a Weekend — Step by Step"
- "How to Start a Vegetable Garden from Scratch"
- "How to Declutter Your Home in 7 Days"
- "How to Deep Clean a Kitchen in Under an Hour"

**Type B (Best-Of):**
- "The 12 Best Robot Vacuums We Tested in Real Homes"
- "The 25 Best Bathtubs of 2026, According to Our Testers"
- "Best Paint Colours for Small Bedrooms, Per Interior Designers"
- "The 8 Best Air Purifiers We've Actually Tested"
- "Best Stand Mixers: Tested and Ranked by Our Kitchen Team"

**Type C (Inspiration):**
- "10 Small Living Room Ideas That Make Any Space Feel Bigger"
- "Before & After: A Dark, Cluttered Kitchen Becomes Light and Airy"
- "Coastal Grandmother Style: How to Bring the Look Home"
- "14 Low-Maintenance Houseplants That Thrive Even If You Kill Everything"
- "The Minimalist Bedroom: 8 Ways to Create Calm in Any Space"

### Author credentials
Senior Home Editor · Interior Design Expert · Master Gardener · DIY & Renovation Expert · Cleaning Lab Tester · Product Review Specialist · Garden Writer

### Trust signals
- "Tested in real homes by our editors"
- "10,000+ products reviewed since 2010"
- "Independent testing — no paid placements"
- "Expert reviewed by certified professionals"
- "Lab tested in our in-house testing facility"

### Product examples
- Kohler Underscore Alcove Bathtub — Amazon $1,076 · Wayfair $1,169
- iRobot Roomba j7+ — Amazon $549 · Best Buy $599
- Dyson V15 Detect — Amazon $649 · Currys £499
- Bissell CrossWave Cordless — Target $299 · Amazon $279
- Philips Hue Starter Kit — Amazon $179 · Best Buy $189
- Benjamin Moore Chantilly Lace — $89/gallon

### Room styles
Modern · Scandinavian · Coastal · Rustic · Maximalist · Minimalist · Industrial · Boho · Farmhouse · Japandi · Mid-Century Modern · Transitional

### Plants
- Monstera deliciosa (Swiss Cheese Plant) — Indirect light · Weekly water · Easy
- Ficus lyrata (Fiddle Leaf Fig) — Bright indirect · When dry · Intermediate
- Sansevieria trifasciata (Snake Plant) — Low light · Monthly · Easy
- Pothos (Epipremnum aureum) — Low to medium · When dry · Easy
- Calathea ornata — Indirect light · Twice weekly · Advanced

---

*Home & Garden Design System v1.1 — FROZEN*
*Extends: base-design-system.md*
*Reference: Good Housekeeping, The Spruce, Better Homes & Gardens, Real Simple, Apartment Therapy*
