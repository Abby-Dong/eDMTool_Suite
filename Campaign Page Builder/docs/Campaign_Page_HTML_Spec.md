# Campaign Page HTML Spec (Hand-coding without Campaign Page Builder)

If you build a campaign page by hand instead of using Campaign Page Builder (CPB), follow these rules so your page matches CPB output and is safe to drop into Magnolia / Duda.

Values below are taken from the CPB **Clean Pro** style (`styles-src/cpb-style-base.css`, `cpb-style-clean-pro.tokens.css`, `cpb-style-clean-pro.tail.css`).

---

## 1. Section Spacing

### 1.1 Horizontal padding (every top-level section)

| Viewport | Left / Right padding |
|---|---|
| ≥ 1400px | `9vw` |
| 1025px – 1399px | `4vw` |
| 768px – 1024px | `32px` |
| ≤ 767px | `6vw` |

```css
.PREFIX-section { padding-left: 9vw; padding-right: 9vw; box-sizing: border-box; }
@media (max-width: 1399px) and (min-width: 1025px) { .PREFIX-section { padding-left: 4vw; padding-right: 4vw; } }
@media (max-width: 1024px) and (min-width: 768px)  { .PREFIX-section { padding-left: 32px; padding-right: 32px; } }
@media (max-width: 767px)                          { .PREFIX-section { padding-left: 6vw; padding-right: 6vw; } }
```

### 1.2 Content width

- Inner content: `max-width: 1600px; margin: 0 auto;`
- Section background (color/image) stays full-bleed; only the inner content is capped.

### 1.3 Breakpoints

Use the same breakpoints as CPB: `1399px`, `1024px`, `767px`.

### 1.4 Vertical padding

TBD. CPB does not define a single vertical-spacing token yet. Keep it consistent across all sections of the same page.

---

## 2. CMS Fragment Rules

Your output must be a **fragment**, not a full HTML document.

### 2.1 Structure

- ❌ No `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`
- ✅ One root wrapper containing everything, including `<style>` and `<script>`:

```html
<div class="PREFIX-page">
  <style>/* all CSS here */</style>
  <!-- sections -->
  <script>/* all JS here */</script>
</div>
```

### 2.2 Naming

- Pick **one unique prefix** per project (e.g. `abc2026-`). Every class must use it: `.abc2026-hero`, `.abc2026-card`.
- ❌ No generic classes: `.container`, `.card`, `.btn`, `.row`, `.w-4`, `.text-blue-500`.

### 2.3 CSS scoping

- ❌ No global selectors: `html`, `body`, `*`, `a`, `img`, `button`, `:root`.
- ✅ Scope resets under the wrapper **using `:where()`** so they don't override your own component classes:

```css
:where(.PREFIX-page) *, :where(.PREFIX-page) *::before, :where(.PREFIX-page) *::after { box-sizing: border-box; }
:where(.PREFIX-page) img { max-width: 100%; height: auto; display: block; }
:where(.PREFIX-page) a { text-decoration: none; }
```

- ✅ CSS variables go on the wrapper, not `:root`:

```css
.PREFIX-page { --PREFIX-primary: #F39800; }
```

- Host CMS may restyle links. Defend card links with `color: inherit` and `text-decoration: none`.

### 2.4 JavaScript

- Wrap every script in an IIFE. No new `window.*` globals.
- All `querySelector` calls must start from the root wrapper, not `document`.
- Avoid inline `onclick=""`. Use `addEventListener` inside the IIFE.

```js
(function () {
  var root = document.querySelector('.PREFIX-page');
  if (!root) return;
  root.querySelectorAll('.PREFIX-faq-item').forEach(/* ... */);
})();
```

### 2.5 Fixed / sticky elements

- Avoid `position: fixed` and high `z-index`. They can cover the CMS header, modals or breadcrumbs.
- If you must use them, keep them namespaced and easy to turn off.

### 2.6 Pre-launch checklist

- [ ] No `html/head/body` tags
- [ ] No global selectors (`html`, `body`, `*`, `:root`, bare tags)
- [ ] Every class carries the project prefix
- [ ] All JS is IIFE-wrapped and scoped to the root wrapper
- [ ] Tested on a real CMS page alongside Header, Footer, Forms and Modals

---

## 3. Brand / CIS

### 3.1 Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Heebo:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200&display=swap" rel="stylesheet">
```

- Font stack: `'Heebo', 'Inter', -apple-system, sans-serif`
- Icons: **Material Symbols Rounded** (`FILL 0, wght 300`)

### 3.2 Recommended Color Palette

These colors are suggestions, not a requirement.

**Primary (Orange)**

| Name | HEX |
|---|---|
| Primary | `#F39800` |
| Primary Dark | `#E57B03` |
| Primary Light 70 | `#F7C265` |
| Primary Light 50 | `#FBE0B2` |
| Primary Light 30 | `#FDEACC` |
| Primary Light 10 | `#FAF3E6` |

**Brand (Blue)**

| Name | HEX |
|---|---|
| Brand | `#004280` |
| Brand Dark | `#003160` |
| Brand Light 75 | `#336899` |
| Brand Light 50 | `#80A0BF` |
| Brand Light 30 | `#DFEBF7` |

**Gray**

| Name | HEX |
|---|---|
| Gray 90 | `#0C0C0C` |
| Gray 80 | `#434447` |
| Gray 70 | `#737B7D` |
| Gray 60 | `#B6BFC1` |
| Gray 50 | `#CFD2D5` |
| Gray 40 | `#E8ECEF` |
| Gray 30 | `#F6F7F9` |
| White | `#FFFFFF` |

**Status & Link**

| Name | HEX |
|---|---|
| Error Dark | `#B52F2F` |
| Error | `#DB3A3A` |
| Error Light | `#FFEEEE` |
| Success Dark | `#025324` |
| Success | `#00893A` |
| Success Light | `#D0E6D4` |
| Link | `#006EFF` |

### 3.3 Typography

| Element | Size | Weight | Notes |
|---|---|---|---|
| Eyebrow | `clamp(10px, 1.1vw, 12px)` | 700 | Uppercase, `letter-spacing: 2px`, primary color |
| Hero headline | `clamp(32px, 5vw, 56px)` | 800 | |
| Headline | `clamp(28px, 4vw, 48px)` | 800 | `line-height: 1.15`, `letter-spacing: -0.01em` |
| Section title | `clamp(22px, 2.5vw, 32px)` | 700 | |
| Subtitle | `clamp(15px, 1.5vw, 18px)` | 400 | `line-height: 1.3`, primary color |
| Body | `15px` (14px ≤ 1024px) | 400 | `line-height: 1.7`, muted color |

### 3.4 Buttons

| Type | Style |
|---|---|
| Primary | Solid primary bg, white text, `2px` primary border |
| Secondary | Transparent bg, primary text, `2px` primary border |
| Common | `padding: 12px 28px; border-radius: 2px; font-size: 14px; font-weight: 600;` |
| Small | `padding: 8px 18px; font-size: 12px;` |

Hover: Primary uses the hover color plus `translateY(-1px)`. Secondary fills with primary.

### 3.5 Cards

- `border-radius: 8px`
- `border: 1px solid #e5e7eb`
- `box-shadow: 0 1px 3px rgba(0,0,0,.04)`
- Hover shadow: `0 6px 24px rgba(0,89,255,.10)`
- Transition: `.25s ease`

### 3.6 Images

Any image URL is acceptable.
