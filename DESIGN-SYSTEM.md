# Aarthi Hatter — Site Design System (v1)

The template every page follows. One system, no exceptions.

## 1. Typography — the rule

**Sans = structure. Serif = reading.** One typeface per job, everywhere.

| Role | Font | Size / Weight | Color |
|---|---|---|---|
| Page title (h1) | Sans | 40px / **700** | `#111827` |
| Section heading (h2) | Sans | 26px / **700** | `#111827` |
| Card title | Sans | 20px / **700** | `#111827` |
| Section label ("Featured", "Latest writing") | Sans | 12px / 600, uppercase, 0.12em | `#6b7280` |
| Eyebrow ("Systems · AI · Security") | Sans | 13px / 600, uppercase, 0.14em | `#6b7280` |
| Body / lede | Serif (Georgia) | 17px / 400 | `#1f2937` |
| Subtitle, byline, disclaimer, meta | Sans | 13–19px / 400 | `#4b5563`–`#6b7280` |
| Pull-quote | Serif, *italic* | 24px / 400 | `#c026d3` |
| Wordmark | Sans | 14px / 600, uppercase, 0.18em | gradient |

**The hierarchy in one line:** wordmark (brand, colored) → eyebrow (quiet label) → title (bold, dominant) → body (serif, reading). Titles are ALWAYS bold sans. There is no second title style.

## 2. Color

- Background: `#ffffff`
- Text levels: `#111827` (titles) → `#1f2937` (body) → `#4b5563` (subtitles) → `#6b7280` (labels/meta) → `#a3a3ad` (footer, fading)
- Accent: royal blue `#2563eb` (links, active nav)
- Gradient (wordmark + tags only): `#2563eb → #9333ea → #db2777` — all stops pass WCAG AA on white
- Pull-quotes: magenta `#c026d3`
- Lines: `#f0f0f3` (hairline, near-invisible)
- Card shadow: `0 1px 3px rgba(16,24,40,.05), 0 12px 32px -10px rgba(16,24,40,.10)` — present but quiet

## 3. Layout

- Container: 960px, 32px side padding
- Essay/article column: 720px (everything inside shares this measure — title, body, pull-quotes, disclaimer)
- Page rhythm: nav (20px pad, 36px gap) → hero → sections (72px apart) → footer (fades)

## 4. Components

- **Nav**: wordmark left (gradient), links right (gray, active = blue)
- **Card**: white, 1px `#f0f0f3` border, 16px radius, soft shadow, whole tile clickable (stretched link), title never changes color on hover
- **Tag**: 12px uppercase, gradient (content) or muted gray (coming soon)
- **PDF pill**: pale blue bg, blue border, `↓ PDF`
- **Disclaimer**: `#f8fafc` bg, `#e8eef8` border, 8px radius, small sans
- **Pull-quote**: centered, italic serif, magenta, spans the content column
- **Footer**: `#a3a3ad`, hairline border — fades into the background

## 5. Page templates

- **Home**: eyebrow → title → lede → section label + card(s)
- **Essay**: eyebrow → title → subtitle → byline (+ PDF pill) → disclaimer → body with pull-quotes → closing
- **About**: two-column (title + portrait | bio) → contact card
- **Selected Work**: eyebrow → title → lede → cards
- **404**: eyebrow → title → lede → back link

## 6. Accessibility

- All text passes WCAG AA (4.5:1) — including the gradient wordmark
- `:focus-visible` outlines on every interactive element
- Cards are fully keyboard-accessible (stretched link + focus-within border)
- No color-only meaning: hierarchy works in grayscale too
