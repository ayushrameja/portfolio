---
title: "Why Your Smooth Scroll Feels Sticky on Android"
description: "Lenis sized a flick's glide from its own frame step. On 90Hz and 120Hz phones that glide died early — or never started at all. Here's the bug, the A/B test, and the fix."
desk: "engineering"
publishedAt: "2026-12-06"
readingTime: "5 min"
tags: ["Scroll","Lenis","Mobile","Touch"]
archivedRoute: "/blogs/sticky-touch-scroll-android"
---

Smooth scrolling is one of those features that works everywhere, right up until it doesn't. I added Lenis to this portfolio so the wheel and touch both ease instead of snapping. On a Mac, on Windows, on an iPhone: butter. On Chrome for Android: dragging a curtain with weights sewn into it.

## The report

"Scrolling feels very hard, like there's a lot of friction." Not broken — sticky. Every flick stopped dead when it should have glided.

## The cause: Lenis measured its own frames, not your finger

When you lift your finger, Lenis decides how far the page should glide. It sizes that glide from `velocity` — how far its own animation moved the page in the last frame. Read that again: the glide depends on frame timing, not finger speed.

Two consequences follow:

1. **Frame rate changes the math.** Chrome on Android draws 90 or 120 frames a second; iOS Safari draws 60. The same flick moves the page in smaller steps at the higher rate, and Lenis raises that step to the power 1.7 when sizing the glide. A high-refresh phone got a dramatically shorter glide. The stickiest scroll was on the phones that should feel smoothest.

2. **One frame could eat the flick entirely.** Lenis returns `velocity` to zero when a catch-up step finishes. If a frame landed between your last `touchmove` and your `touchend`, the glide was zero. Not smaller — zero.

I confirmed it with synthetic touches: the same 300px flick glided the page 1,000px one run and 0px the next. A coin flip, weighted toward "nothing happens."

## The fix: measure the finger

Stop asking Lenis how fast it moved. Ask the browser how fast the finger moved:

- Record the last ~80ms of touch positions, with passive listeners in the capture phase, so the script sees the finger before Lenis acts on it.
- On `touchend`, compute the finger's speed in pixels per millisecond from that trail.
- Hand Lenis that speed, converted to pixels per 60Hz frame (multiply by 16.7), as its velocity through the `virtualScroll` hook.
- If the finger rested for more than ~60ms before lifting, the glide is zero. That's a drag, not a flick, and it should stay put.

Now the glide depends on the finger alone. Every phone, every refresh rate, the same physics.

## The result

The same synthetic flicks glided 957px and 1,293px afterwards — the spread is test-harness timer jitter, not the device. A slow drag glided a little, as it should. And the real test, a real Android phone in a real hand, scrolled like every other device.

## Lessons

- **Don't tie physics to frame timing.** Anything derived from "how far did the last frame move" is secretly a frame-rate-dependent feature, and frame rate is a hardware lottery.
- **60Hz hides the bug.** I developed on a laptop. The bug only existed on high-refresh phones, which is exactly where users were.
- **A/B against the stashed fix is cheap proof.** Same synthetic input, old code versus new code, glide measured in pixels. Ten lines of test harness beat an hour of "feels better to me."