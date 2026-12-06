# Directions

Feature decisions, corrections, and change history live here. Each topic records the accepted baseline, how we reached it, and what remains undecided.

## Topics

- [Loading screen and hero](loading-screen.md): shared rounded panel, two-turn page-fold loader in the hero palette, rejected approaches, and the centred dark hero with edge glow, grain, and gradient logo-shape tiles.
- [Site design system and pages](site-design.md): the user's design values, tokens and shared classes, the open patterned sections below the hero, the dock and layout, and how the work, experience, notes, contact and 404 pages were rebuilt and audited.
- [Scroll story](scroll-story.md): Lenis smooth scrolling, pieces that arrive with the scroll, the lean (skew) that follows scroll speed, and the drifting section patterns.
- [Notes content](notes-content.md): the honest-dated baseline for new notes, the rejected backdating proposal, and how `archivedRoute` and the redirects test constrain new posts.
- [Blog archive](blog-archive.md): the separate public archive repo carrying the backdated old-blog commits on the sparse graph months, and how it supersedes the portfolio-only honest-dating baseline.

## Updating a record

Keep these sections in each topic:

1. **Current direction:** the latest user-approved requirements and status.
2. **Implementation:** relevant files and behavior, checked against the code.
3. **Change history:** dated changes, reasons, corrections, and lessons.
4. **Verification:** checks performed and their limits.
5. **Deferred decisions:** questions intentionally left for later.

Update an existing topic when refining the same feature. Add a new file and index entry for a separate feature. The root [AGENTS.md](../AGENTS.md) instructs agents to read and maintain these records.
