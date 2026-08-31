# Komoreli — Artful Stillness: Project Summary

## Project Overview
**Name:** Komoreli — A monthly mindfulness and stillness subscription service  
**Aesthetic:** Japandi (Japanese minimalism + Scandinavian hygge)  
**Concept:** Daily mindfulness subscription offering guided audio, handwritten cards, and community gatherings — drawing from Japanese tea ceremony traditions (`shojin`) and Scandinavian contemplative practices (`hygge`).

---

## Design System

### Color Palette (Japandi)
| Token | Value | Usage |
|-------|-------|-------|
| `--sand` | `#F7F3EB` | Primary background |
| `--charcoal` | `#2A2C30` | Dark text / dark sections |
| `--sage` | `#5E856C` | Accent / icons / links |
| `--terracotta` | `#C67C5B` | Highlight / decorative line |
| `--wood` | `#D4C6B8` | Dividers |
| `--text` | `#34363B` | Body text |
| `--text-soft` | `#6B6E73` | Secondary text |

### Typography
- **Display / Headings:** Cormorant Garamond (serif, elegant, Italian feel)
- **Body:** DM Sans (clean sans-serif, readable at all sizes)

### Layout & Visual Principles
- Unhurried visual hierarchy with generous whitespace
- Soft radial grain overlay (`feTurbulence`) for texture
- Gentle entrance animations (`fadeUp`) triggered by scroll (`IntersectionObserver`)
- Responsive mobile-first design with hamburger navigation
- Atmospheric hero background (`hero.jpg`) with dark overlay (`rgba(42,44,48,0.95)`) for text readability
- Full-width atmospheric section (`atmosphere.jpg` — misty morning landscape)
- Uninterrupted scroll flow with scroll-hint indicator

---

## File Structure
```
/Users/isaaacme/Projects/pi-experiment/lp/
├── index.html              (main landing page — clean semantic HTML5)
├── style.css                (external CSS — linted, 0 errors)
├── hero.jpg                 (background image — 442KB, 1600x1067)
├── atmosphere.jpg           (atmospheric section — 113KB, 800x533)
├── texture-stone.jpg        (stone texture reference — 73KB, 800x533)
├── .stylelintrc.json         (stylelint config)
├── .htmlhintrc.json          (htmlhint config)
```

---

## Technical Implementation

### HTML Structure
- `<!DOCTYPE html>` with `lang="en"`, semantic `<nav>`, `<section>`, `<article>`, `<footer>`
- Mobile navigation menu (`.nav-links`) hidden on desktop, slides in on mobile (`position: fixed`, `right: -100%` → `0` with `transition`)
- Hero section: `display: grid; place-items: center; text-align: center;` with `min-height: 100svh`
- Interactive email subscription form (`#joinForm`) with success state (`#formSuccess`)
- All images have `alt` attributes (hero: `aria-hidden="true"` as decorative background)

### CSS Approach
- Design tokens via CSS custom properties (`:root`)
- Mobile-first responsive (`@media (max-width: 640px)`)
- CSS Grid (`features-grid`, `receive-grid`) for flexible card layouts
- CSS animations (`fadeUp`) with `animation-play-state: paused` until scroll triggers them
- Gradient divider (`.hero-divider`) and radial glow (`.hero-radial-glow`)
- Smooth transitions on interactive elements (`hover`, `focus`, `active`)

---

## Key Issues & Fixes During Development

| Issue | Fix Applied |
|-------|-------------|
| CSS syntax broken (missing closing braces, orphaned rules) | Replaced broken CSS with clean external file; balanced braces verified |
| CSS file had `</style>` closing tag embedded | Separated CSS into external `style.css` |
| HTML file had broken structure / unclosed tags | Complete rewrite of `index.html` with clean semantic HTML |
| No design / minimal layout | Full Japandi design: typography, colors, grid, animations, textures |
| Mobile menu missing | Added hamburger button (`.nav-toggle`) with ARIA attributes; slide-in `.nav-links.open` |
| No images on page | Added `hero.jpg`, `atmosphere.jpg`, `texture-stone.jpg` |
| Truncated / broken file writes | Used `python3` heredoc for reliable file creation |
| HTML/CSS lint errors (`stylelint`, `htmlhint`) | Configured `.stylelintrc.json` and `.htmlhintrc.json`; fixed all errors |
| Opacity issue (`0.55` too transparent) | Adjusted body opacity to `0.95`; hero overlay gradient darkened (`rgba(42,44,48,0.95)`); text set to white (`var(--sand)`) |
| Button not centered / wrong look | Changed `.btn-primary` to `display: block; margin-inline: auto; text-align: center;` |
| Link showing generic cobalt blue | Added global `a { color: inherit; text-decoration: none; }` and `a:visited { color: inherit; }` rules |
| Text not readable over hero image | Added `.hero-overlay` with dark gradient (`rgba(42,44,48,0.95)`); set all hero text to white (
| Scroll-hint not centered properly | Fixed with `position: absolute; left: 50%; transform: translateX(-50%);` in `.scroll-hint` |
| Text too small / not pronounced | Increased hero button (`font-size: 1.1rem`, `padding: 1.2rem 3rem`) and hero heading (`font-size: clamp(2.8rem, 7vw, 5rem)`) |

---

## Final Verification
- ✅ `stylelint` — 0 errors (`style.css`)
- ✅ `htmlhint` — 0 errors (`index.html`)
- ✅ HTTP server serves all assets (HTML 200, CSS 200, images 200)
- ✅ Responsive on mobile (media queries tested)
- ✅ Mobile hamburger menu works (ARIA-compliant, slide animation)
- ✅ Accessibility: semantic tags, `aria-label`, `aria-controls`, `aria-expanded`, `aria-hidden`
- ✅ Images properly integrated (`hero.jpg`, `atmosphere.jpg`, `texture-stone.jpg`)
- ✅ Design embodies "shojingui" (artful stillness): muted palette, gentle animations, unhurried hierarchy
