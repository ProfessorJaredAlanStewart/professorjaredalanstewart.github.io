# Site upgrade — August 2026

Drop these files into the repo root (they replace existing files).

## Fixed
- **Mobile nav couldn't scroll to Home** on show-up-fort-worth.html and
  build-your-own.html. Root cause: `justify-content: center` +
  `overflow-x: auto` clips left-side overflow outside the scrollable area.
  Replaced the fragile centered-overflow pattern on all 7 nav pages with
  auto-margin "safe centering" (centered when there's room, fully
  scrollable when there isn't). The old per-page 1150px media patches
  are removed as dead code.

## New
- **Pinned "★ Home" brand button** at the left of the nav on every
  subpage (★ JAS on the homepage), outside the scroll area — always one
  tap from home regardless of scroll state. The old "← Home" item inside
  the scrolling list is removed as redundant.
- **Scroll cue**: a right-edge fade appears on the nav whenever links sit
  off-screen; on subpages the active link auto-centers on load.
- **Fifth persona card** on the homepage ballot strip: "I live here" →
  Show Up in Fort Worth.
- **"Details verified August 2026" line** on the Show Up guide with an
  email invitation to report stale info.
- **Council speaking instructions** on Show Up converted from a 110-word
  sentence chain into 4 numbered steps.
- **Escape hatch** on the-unmeasured-mandate.html: typewriter-styled
  "← jaredalanstewart.com" link at the top of the page.

## Accessibility
- Decorative ★ separators marked `aria-hidden="true"` (screen readers no
  longer announce "black star" between every link).
- Active nav link now uses `aria-current="page"` + one CSS rule instead
  of inline styles — screen readers announce which page you're on.
- Contact links on subpages point to `index.html#contact` (relative), so
  local previews work without the live domain.

## Housekeeping
- Footer "Updated" dates refreshed to August 2026.

---

# Site upgrade — June 2026

Drop these files into the repo root (they replace existing files and add new ones).
Old .jpg files are included in optimized form so nothing external breaks, but all
pages now serve .webp.

## Fixed
- **Duplicate Open Graph tags** on index.html — two competing sets meant link
  previews (Canvas, Teams, social) could grab the wrong title/description.
  Now one canonical set.
- **Social card**: og:image was a 509KB portrait photo; platforms want 1200×630
  landscape. New `og-card.jpg` generated from the JFK photo, used sitewide.
- **No reduced-motion support**: reveal animations, stripe shimmer, and smooth
  scroll now all respect `prefers-reduced-motion` (CSS + JS).
- **No skip-to-content link**: added (keyboard/screen-reader users).
- **Images**: all photos converted to WebP (~1MB lighter sitewide), QR card
  PNGs quantized (roughly half size), `loading="lazy"`, `decoding="async"`,
  and explicit width/height added to prevent layout shift.

## New
- **JSON-LD structured data** on index.html: Person schema + each flagship
  project marked up as a free `LearningResource`. This is what lets Google
  surface CAP/TIA/Treks for education-related searches. Validate at
  https://search.google.com/test/rich-results
- **"Mark Your Ballot" wayfinding strip** under the hero quote: routes
  students → Treks, instructors → projects, the curious → impact stories.
  Checkbox fills in on hover. (See note on the #impact anchor below.)
- **404.html** — on brand. "What's next?"
- **robots.txt + sitemap.xml** — then submit the sitemap in Google Search
  Console (free, 5 minutes) so the LearningResource markup gets crawled.
- **License line in the footer**: I used CC BY-NC-SA 4.0 as the suggested
  default — *confirm this is the license you actually want* (BY-NC-SA = credit
  required, no commercial use, adaptations shared alike). Swap the link/text
  if you prefer CC BY or another.

## After deploying
1. Submit sitemap.xml in Google Search Console.
2. Re-scrape your URL at https://developers.facebook.com/tools/debug/ and
   https://www.linkedin.com/post-inspector/ so cached previews update.
3. Confirm the license choice in the footer.

## Round 2 (same day)
- **Image stretch fix**: the width/height attributes added for layout stability
  map to CSS properties as low-priority hints; the stylesheet overrode width
  but not height, so the clapperboard photo rendered 340px x 1200px. Added a
  base `img { height: auto; }` rule to all four pages — attributes still
  reserve layout space, class-level rules (gallery crops) still win.
- **"Drop CAP into your LMS" panel** on projects.html, directly under the CAP
  card: collapsible 5-step adoption guide (skim → scope → LMS assignment →
  rubric → localize) with an email CTA. The home-page ballot's instructor
  choice now deep-links to it (projects.html#adopt-cap) and it auto-opens
  on arrival.

## Round 3 — Show Up in Fort Worth (publish-ready)
- New page show-up-fort-worth.html with verified speaker/comment card
  mechanics from the City Secretary's instructions.
- "Show Up" added to the nav on all four existing pages; the new page's nav
  highlights itself in gold like the others.
- sitemap.xml updated with the new URL.


## Ol' Stew on the Projects page (Dec. 29, 2026)
- On projects.html, Ol' Stew rises from the bottom of the screen on his rocking
  horse about half a second after the page loads, stays three seconds, and goes
  back down. New image: ol-stew-horse.webp.
- Decorative only: aria-hidden, pointer-events off, removed from the page when
  it finishes, and skipped for visitors with reduced motion turned on.
- To remove it, delete the marked block just above `</body>`.
