# Winx Club — Card Tracker

A free, fan-made collection tracker and checklist for the Kayou *Winx Club: Fairy Diary* collectible cards and *Costume Party* mini cards, Series 1:

- **Magic Edition** — 123 cards, 14 rarities
- **Daily Edition** — 94 cards, 9 rarities
- **Costume Party Edition (Mini)** — 45 mini cards, 8 rarities, all its own cards
- 62 cards are the same in Magic and Daily, so there are 200 different cards in total (155 Fairy Diary + 45 Mini)
- PR box-topper cards, one free per box: 1 in Magic (PR-004), 3 in Daily (PR-001 to 003), 3 in Mini (PR-001 to 003)
- Midnight Sun PR cards (Zara Larsson × Winx Club collector boxes, January 20, 2027), random in boxes: 3 in Magic (WFD02-PR-002, 003, 005), 1 in Daily (006), 1 in Mini (004)
- PR cards can be tracked but don't count toward the 123 / 94 / 45 or the progress bar

Live at **https://winx-tracker.vercel.app/**

## What's in here

| File | What it is |
|------|------------|
| `index.html` | The whole app: page, styles, code and the card list. |
| `img/` | Card art as small WebP files. Shared cards have one file (e.g. `tr-001.webp`); edition-only cards start with `m-` (Magic), `d-` (Daily) or `c-` (Costume Party Mini). Images load lazily as you scroll. |
| `og-cover.svg` / `og-cover.png` | The share image for links on social media (1200×630). Edit the SVG, then re-render the PNG. |
| `favicon.svg`, `favicon-48.png`, `apple-touch-icon.png` | The fairy wings tab icon, a PNG fallback, and the phone home screen version. |
| `robots.txt`, `sitemap.xml` | For search engines. Update the sitemap's `lastmod` when the page changes. |
| `vercel.json` | Cache and security headers. |

## How it's served

Plain static files on Vercel (framework preset **Other**, no build step). `index.html` is served at `/`. No server code.

## Saving

Counts and serial numbers save in the visitor's browser (local storage), keyed by card code. **Export backup** downloads a `.json` file; **Import backup** restores it and drops anything it doesn't recognise.

## Accessibility

Aims for WCAG 2.1 AA: skip link, labelled controls, every card described by name, character and code, announcements when counts or editions change, keyboard focus kept after the cards redraw, AA colour contrast, and sparkles that stop after 4 seconds (none with reduced motion).

## Not affiliated

Fan-made. Not official or affiliated with Winx Club, Rainbow or Kayou in any way. Card names and groupings come from Kayou's checklist and may not be 100% accurate.
