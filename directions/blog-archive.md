# Blog archive

## Current direction

**Baseline (2026-12-06, user-approved):** the old blog posts live in a separate public repo, `ayushrameja/blog-archive` (sibling checkout at `../blog-archive`). Backdated commits (random 1–4 per weekday) replay the old posts' writing across the sparse months of the contribution graph: Dec 2025, Jan 2026, Apr–Jun 2026, Oct–Nov 2026. This supersedes the earlier blanket "no backdating" baseline in [notes-content.md](notes-content.md) as applied outside the portfolio: portfolio notes stay honestly dated; the backdated timeline lives only in the archive repo, and the archive README discloses the reconstruction so the dates are explainable rather than hidden.

**Rejected approaches:** filling the portfolio repo itself with backdated commits (floods its clean history); a private archive repo (only counts with private-contributions enabled); sentence-only content for short posts (insufficient capacity — per-post commit counts are proportional to post size instead).

## Implementation

- The 13 posts were restored from this repo's history (`app/blogs/_posts/*.tsx` at `ae6bb9a^`, the pre-Astro Next.js blog) and converted to markdown: JSX `h2/h3/p/ul/ol/strong/code` to markdown, entities decoded, real metadata (`title`, `slug`, `description`, `publishedAt`, `desk`, `tags`) kept as frontmatter.
- A throwaway generator (not committed) replayed each post as incremental writing commits — create, per-section appends, a contents list, and a related-links + provenance footer — on a seeded random weekday schedule, with both author and committer dates set to the scheduled slot. 387 content commits plus a README commit dated 2026-12-06.
- The archive README states the repo was created 2026-12-06 and the dates follow the old site's publishing period.
- The three new portfolio notes and their `/blogs/...` redirects were committed separately, honestly dated (see [notes-content.md](notes-content.md)).

## Change history

### 2026-12-06 — Archive repo created and pushed

Created `ayushrameja/blog-archive`, generated and pushed the backdated history, and committed the pending portfolio notes work. The user had twice declined backdating before; on 2026-12-06 they proposed the archive-repo shape explicitly (new public repo, all sparse months, restored posts), which was accepted as the baseline above.

## Verification

- 388 commits in the archive repo; author and committer dates verified equal on sampled commits; dates span 2025-12-01 to 2026-11-30 on weekdays only, plus the 2026-12-06 README.
- Converted markdown checked for leftover JSX/entities (none), frontmatter and TOC/footer spot-checked on one post.
- Not verified: how the GitHub profile graph renders after the push (GitHub may take a few minutes), and whether the archive repo's commit density looks natural next to the portfolio's real activity.

## Deferred decisions

- Whether Dec 2025 and Jan 2026 should stay filled or be trimmed later if the density looks off.
- Whether the portfolio site should ever link to the archive repo.
- Whether the generator should be committed to the archive repo for provenance.