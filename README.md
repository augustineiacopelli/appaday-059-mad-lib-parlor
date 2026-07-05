# AppADay #059 — Mad Lib Parlor

**Category:** Creative (C)
**Live:** https://augustineiacopelli.github.io/appaday-059-mad-lib-parlor/
**Part of:** [AppADay](https://augustineiacopelli.github.io/appaday/) — one app, every day.

## What it does

Mad Lib Parlor is a fill-in-the-blank story generator. Choose one of four short stories (a parish potluck gone sideways, a homebrew day that boils over, a campus committee meeting that won't end, or a pilgrimage with one wrong turn), supply the requested nouns, adjectives, verbs, and numbers, and the app types the finished story out on a parlor-game paper card. Copy the result to share it anywhere.

## Why it exists

Day 59 of AppADay, built on a tight time budget. The mad lib format was picked specifically because it is self-contained, needs no AI calls or external accounts, and can be fully tested end to end in minutes — a good fit for a day with almost no build time.

## How to use it

1. Pick a story from the four available.
2. Fill in every requested word or phrase.
3. Tap "Reveal the Tale" once all fields are filled.
4. Read the typed-out result, copy it, or start a new story.

## Design

The visual language leans into an old carnival parlor-game feel: deep maroon and gold against warm cream paper, a typewriter monospace font for story text paired with a rounded display face for headers, and a letter-by-letter typing animation when the story reveals. No frameworks, no build step — vanilla HTML, CSS, and JavaScript in a single file, CDN font import only.

## Technical notes

- Single-file vanilla HTML/CSS/JS, mobile-friendly down to a 375px viewport.
- No `localStorage`, no external APIs — everything runs client-side with no persistence between visits.
- Clipboard copy uses the standard `navigator.clipboard` API with a fallback message if unsupported.
