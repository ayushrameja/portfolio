# Notes content

## Current direction

**Baseline (2026-12-06, user-accepted):** new notes are written from real work already in this repo and dated honestly at writing time. The Feb–Apr 2026 notes keep their existing dates; the Apr–Dec 2026 publishing gap stays as-is, and any future filling of the timeline happens by publishing for real, going forward.

**Rejected approach (2026-12-06):** the user proposed backdating posts across Feb–Nov 2026 (and filler commits on GitHub) to make activity timelines look consistent. Backdating was declined as fabrication — commit and post dates that misrepresent when work happened are discoverable (git metadata, build artifacts) and would undercut the portfolio's credibility if noticed. The user accepted the honest-dated alternative ("ok fine").

## Implementation

Three engineering notes added on 2026-12-06, each sourced from recorded work in [scroll-story.md](scroll-story.md) and its commits:

| File | Story source |
| --- | --- |
| `sticky-touch-scroll-android.md` | The 2026-12-03 Chrome Android flick-glide fix (commit `2bd4ce2`): finger-speed sizing via `virtualScroll` instead of Lenis's frame-derived velocity. |
| `frame-callbacks-hide-paint-cost.md` | The 2026-11-13 skew-lag fix: rAF timings green while a Chrome trace showed 3,059 raster tasks / 486ms; compositor layers brought it to 1,280 / 44ms. |
| `scroll-reveal-halfway-commit.md` | The reveal system's rules: progress-driven arrival, never-backwards, halfway commit, staggered starts, reduced-motion default. |

Schema notes (`src/content.config.ts`): every note needs `archivedRoute`, and `scripts/legacy-routes.mjs` enforces it equals `/blogs/<slug>` and generates a 301 from that legacy path. New notes therefore carry `archivedRoute: "/blogs/<their-slug>"` even though no old site ever served those URLs; the redirect is harmless and keeps the generator's invariant. `tests/redirects.test.mjs` pins the note count (now 16) and must be bumped when notes are added.

## Change history

### 2026-12-06 — First honest-dated notes from repo work

Added the three notes above. Regenerated `public/_redirects` (now includes the three new `/blogs/...` pairs) and bumped the pinned count in the redirects test.

## Verification

2026-12-06: `pnpm check` 0 errors/warnings/hints (52 files); `pnpm test` 7/7 after the count bump; `pnpm build` 38 pages (was 35). Not verified: how the notes read on the rendered pages, and the notes index ordering with three same-day dates.

## Deferred decisions

- Whether the user edits, reorders, or re-dates these drafts before publishing (dates should stay honest — the day they actually publish).
- Whether more notes should be written from other recorded work (loading screen, contact-form Workers SMTP, the reveal/nav transitions rework).
- Whether same-day publication dates on the index look right or should be spread across real publish days.