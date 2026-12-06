---
title: "Frame Callbacks Were Fine. The Paint Wasn't."
description: "My scroll-skew effect lagged even though every requestAnimationFrame callback ran in 16.7ms. A Chrome trace showed why: 3,000+ raster tasks. Frame timing measures your JavaScript — not what the browser must repaint to draw it."
desk: "engineering"
publishedAt: "2026-12-06"
readingTime: "4 min"
tags: ["Performance","Chrome DevTools","Rendering"]
archivedRoute: "/blogs/frame-callbacks-hide-paint-cost"
---

I added a lean to this portfolio: top-level sections skew a degree or two in proportion to scroll speed, eased, and removed at rest. It sounds cheap. A transform is just a matrix, right?

The first person to try it said: "The scroll is smooth, but I see the skew lagging."

## The verification that passed and lied

The first thing I measured was `requestAnimationFrame` callback duration, wheeling down the page and back up. Median 16.7ms, 99th percentile 16.8ms, one stray 33ms frame. Green. Confident. Wrong.

## What the trace showed

A Chrome performance trace of the same scroll: **3,059 raster tasks, 486ms of raster work.**

The skew was an inline transform on elements that were not on compositor layers. So every frame, Chrome repainted everything visible inside those elements — images, grain overlays, gradients — just to draw them a degree differently.

Here's the trap: `requestAnimationFrame` callbacks measure main-thread JavaScript. Rasterization happens off the main thread. My instrumentation was measuring the wrong thread, and the page was paying for it on the right one.

## The fix: layers

Anything that gets transformed per frame must already be a picture on the GPU:

- Pieces in motion get `will-change: transform, opacity` — temporarily, until they arrive, not forever. Layers cost memory, and the page has plenty of pieces.
- Pieces that lean continuously stay promoted for as long as they lean.

The same trace afterwards: **1,280 raster tasks, 44ms.** With the lean and drift switched off entirely: 1,304 tasks, 32ms. The skew now costs about what plain scrolling costs, which is the actual goal — not "free," just invisible.

I also shortened the lean's easing from 140ms to 90ms. Part of the "lag" was the effect faithfully easing toward a value that was already stale.

## Lessons

- **Frame callbacks alone do not show paint cost.** If you transform large elements per frame, trace it and read the raster work, not just frame times.
- **"60fps" in the profiler can coexist with a janky page.** The compositor and raster threads keep their own budgets, and your JavaScript can stay inside theirs while they drown.
- **`will-change` is a scalpel, not a blanket.** Promote what moves, demote what's done. Promoting everything trades one cost for memory pressure.