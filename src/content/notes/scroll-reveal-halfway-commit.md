---
title: "Scroll Reveals That Never Leave Anything Half-Arrived"
description: "I replaced timer-based reveal animations with scroll-progress arrivals. The rule that matters: past halfway, a piece commits and finishes on its own — so stopping mid-scroll never leaves a half-animated card."
desk: "engineering"
publishedAt: "2026-12-06"
readingTime: "5 min"
tags: ["Animation","Scroll","Frontend","UX"]
archivedRoute: "/blogs/scroll-reveal-halfway-commit"
---

Most scroll-reveal setups are timer-based: an observer spots the element, adds a class, CSS runs a fixed-duration transition. It's simple, and it has one flaw nobody notices until it bites — once the animation starts, the element is on a clock. Stop scrolling mid-animation and the piece is wherever its timer left it.

I rebuilt the reveals on this portfolio around scroll position instead. Every piece of content is a "piece" with one number: progress from 0 to 1, written as you scroll. It starts arriving when its top reaches the foot of the viewport and is fully arrived after a further 30% of viewport height. CSS maps that number to the look — fade and rise, slide from a side, grow, or a heading's words rising one after another. No timers. The scroll is the timeline.

That makes the page deterministic: the same scroll position always looks the same. But determinism alone wasn't enough. Three rules did the real work.

## 1) Progress never runs backwards

Scroll up and arrived pieces stay arrived. Replaying the animation on every direction change turns the page into a carousel — you're not revealing content, you're performing it.

## 2) Past halfway, a piece commits

This rule exists because of a bug. In the first build, stopping mid-scroll left pieces half-turned — a company logo disc resting as a diamond, looking either broken or abstract depending on your generosity.

The fix: once a piece passes 50% of its arrival, it commits and finishes by itself, regardless of where the scroll is. Before halfway it's still scrubbable. After that, it's done. You can stop scrolling anywhere on the page and never find something half-arrived.

## 3) Pieces arrive in sequence, not in unison

- Pieces in one row start 56px of scroll apart, left to right.
- A piece nested inside another (a disc in a card) starts after its parent.
- A piece waits until the one before it is under way.

The result reads as choreography. Without the staggering, everything in view pops at once and the effect is noise.

## The edge cases that made it trustworthy

- **Already-seen pieces finish instantly.** On load or an anchor jump, pieces above the viewport are complete with no animation. Nobody wants to watch a replay of what they missed.
- **Reduced motion is the default, not the fallback.** Without JavaScript, or with `prefers-reduced-motion`, nothing is hidden, there's no smooth-scroll library, and everything is visible. The reveal is an enhancement; content never depends on it.
- **The script arms itself.** A head script adds a class only when JS runs, motion is allowed, and `IntersectionObserver` exists. No class, no script, no hidden content — and a four-second timer removes the class if the script never arrives.

## Small implementation notes

- Progress lives in a CSS custom property (`--p`), registered with `inherits: false`, so writing it on a card doesn't restyle the card's contents.
- Pieces in motion get `will-change` until they arrive, then it's dropped — layers are rented, not owned.
- Finished pieces get a class and lose their inline `--p`; state lives in CSS, not in a thicket of attributes.

## Lesson

Design reveals for interruption. Users don't complete scroll gestures; they abandon them. Timer-based animations can't express "finish this now" — progress-based ones can, and the halfway commit is the simplest form of that idea.