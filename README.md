# Handoff: "No Two Alike" — Storyboard Document

## Overview
A single-page, printable storyboard for a 26-second cinematic documentary short titled **"No Two Alike"** about a university strengths coach named **Akesha**. The page is organized around the **five-moment storytelling framework** (Establishing → Introduction → Conflict → Climax → Resolution) and documents all eight shots in the film, plus an embedded reel of three reference/final videos.

Use cases for the live build:
- A class deliverable / portfolio piece displayed in a browser
- A printable PDF turn-in
- A template the same author could clone for future storyboards

## About the design files
The file in this bundle (`storyboard.html`) is a **high-fidelity design reference created in HTML/CSS**. It is *not* meant to be shipped verbatim — the goal is to **recreate this layout inside the target codebase's environment** (React/Next.js, Vue, Astro, SwiftUI, native, etc.) using whatever component library, design-token system, and routing pattern that codebase already uses. If no environment exists yet, pick the framework most appropriate for the project (Astro or Next.js are well-suited because the page is mostly static content with three embedded iframes).

Everything is inline in a single file for portability; in a real codebase you should split the masthead, five-moment arc, shot board, reel, and colophon into separate components.

## Fidelity
**High-fidelity.** Pixel-perfect mockup with final colors, typography, spacing, and interactions. Recreate the visual exactly. Substitutions for component primitives (e.g. swap a hand-built card for the codebase's `Card`) are fine as long as the visible result matches.

---

## Screens / Views

Only one screen: a long-scroll editorial document. Read top to bottom:

### 1. Masthead
- **Purpose:** Project slate / title card. Establishes the editorial-film-school tone.
- **Layout:** 2-column grid (`1fr auto`), aligned to the bottom, with an 18px bottom padding and a 1.5px solid-ink bottom border.
- **Left column:**
  - **Eyebrow row:** mono caps, 11px / `letter-spacing: 0.22em`, color `--ink-soft`. A 6px crimson dot, followed by `· · ·` separators. Content: "Project No. 04 / Storyboard & Pre-Vis · Five-Moment Framework · Cinematic Documentary"
  - **Wordmark:** display serif (`Instrument Serif`), 112px, line-height 0.88. "No Two" on line 1, italicized amber-deep **"Alike"** on line 2 with a non-italic period.
  - **Subtitle:** italic display serif, 26px, color `--ink-soft`. "A short documentary about a strengths coach & the report that is never the same twice."
- **Right column (slate):** 2-column definition list, 11px JetBrains Mono, uppercase, 0.06em tracking, white-translucent background with 1px ink-mute border. Keys are `--ink-mute` 500, values are `--ink` 700.
  - Project, Subject, Format, Runtime, Frames, Tools, Storyboard

### 2. Logline strip
- **Purpose:** Pairs the lead character's reference photo with the logline and production notes.
- **Layout:** 3-column grid `220px 1fr 320px`, 32px gap, 28px vertical padding, bordered bottom by `--grid`.
- **Column 1 — Charchip:** 1px ink border, 10px padding, paper-deep background. Inside: 4:5 aspect photo (`object-fit: cover; object-position: 50% 25%`) with a mono caption row below ("AKESHA · LEAD" / "REF 01").
- **Column 2 — Logline:** display serif 38px, line-height 1.12, "no wrap"-pretty. Small eyebrow above ("Logline"). Key phrase *"never the same one twice"* italicized in `--amber-deep`.
- **Column 3 — Meta-card:** white-translucent box, 1px ink-mute border, 6 rows separated by dashed `--grid` borders. Key/value pairs (Aspect, Palette, Lensing, Lighting, Dialogue frames, B-Roll frames).

### 3. Five-moment arc
- **Purpose:** Timeline visualization of the story arc.
- **Layout:** Bordered box (1px ink) with paper-deep background and a top-light gradient. 20×24px padding.
- **Header:** flex space-between. Title is a display-serif 22px with italic amber "five-moment". Right-aligned mono runtime label.
- **Track:** 5-column grid, 14px gap. A horizontal 1.5px ink-soft line runs across at the 14px-from-top mark (placed via `::before` on the track).
- **Each beat:**
  - 14px circle marker at top center (placed via `::before` on `.beat`). Filled with `--amber` when `[data-active]` is set (all 5 are active in this design).
  - Mono name (Moment I–V), 10px caps, 0.22em tracking
  - Display-serif label (Establishing / Introduction / Conflict / Climax / Resolution), 22px
  - Frame-range pill: mono 10px, color `--amber-deep`
  - Short body-serif description, 13px, `--ink-soft`

### 4. Shot board (the storyboard grid)
- **Section head:** thick 1.5px ink bottom border, baseline-aligned flex. Mono "A · 08 frames" (left), display-serif 44px "Shot board", italic body-serif "Read left → right..." (right, margin-left:auto).
- **Grid:** 2 columns, 28px gap.
- **Each frame card:**
  - **Container:** 1px ink border, paper-deep with top-light gradient, 2-axis shadow (`2px 3px 0 rgba(26,31,51,0.08), 0 14px 28px -16px rgba(26,31,51,0.25)`).
  - **Slug bar** (`.frame-top`): dark `--slug` background, cream text, mono 10px, 0.12em tracking, `white-space: nowrap`, `overflow: hidden`.
    - Frame number badge: amber background, slug text color, 700 weight, 2×7px padding
    - Slot info: `XX · SHOT TYPE / SCENE NOTATION` separated by amber pipe `/`, scene in `--c8b886`
    - Right side: duration badge with 1px border
  - **Image** (`.frame-image`): 2.39:1 anamorphic. Black background (#0a0a0a) with thin #2a2a2a top/bottom borders. Image fills with `object-fit: cover`.
    - 4 corner overlays (TL/TR/BL/BR): mono 10px caps, cream text with text-shadow, slight gradient backdrop, 6×9px padding. Conventional film-slate metadata (scene/take, lens, camera move, lighting).
    - Subtitle overlay (frames 3, 5, 7 only): centered, 8% horizontal padding, body-serif 500 weight, 17px, white with heavy text-shadow stack. Quoted dialogue.
  - **Body** (`.frame-body`): 16×18px padding, flex-column with 12px gap.
    - **Action:** body-serif 15px. Inline `.stage` label is mono 10px caps amber-deep.
    - **Dialogue:** white-translucent block, 3px amber left-border. Speaker name in mono 10px caps `--ink-mute`. `.silent` variant uses italic ink-mute text and ink-mute border.
    - **Prompt:** dashed-grid top border. Mono 11px, line-height 1.5. `.ptag` heading "Runway / Veo prompt" is mono 9.5px amber-deep caps.

**Frame 04 is special** — instead of an image, it contains a CSS-built laptop-screen mockup of a CliftonStrengths dashboard:
- Dark gradient `linear-gradient(135deg, #1c2030 0%, #11141f 100%)` with a radial warm-light overlay
- White paper-deep "report" card, 78% width, perspective `rotateX(2deg)`, heavy shadow
- Report header: display-serif name "AKESHA J." + mono date/title
- 4-domain header row (red Influencing, blue Executing, green Relationship, purple Strategic)
- Ranked theme list with mono numbers, colored progress bars, body-serif theme labels
- A drifting "▲" cursor at 62%/58%, rotated -15deg

### 5. The reel (embedded videos)
- **Section head:** identical pattern to shot board ("B · 03 clips", "The reel", note).
- **Layout:** 3-column grid `1.55fr 1fr 1.55fr`, 22px gap, `align-items: start`. Two wide 16:9 videos flank a vertical 9:16 short.
- **Each clip card** mirrors the frame card pattern:
  - Slug bar with take number badge, type tag, scene label, format badge (16:9 / 9:16)
  - Black video container with the proper aspect ratio (`16/9` or `9/16`), iframe inside `position: absolute; inset: 0`
  - Caption block: mono meta (take label), display-serif 22px title with italic amber-deep key word, body-serif 13.5px description
- **Responsive:** under 1080px the grid collapses to single-column and the 9:16 short is constrained to `max-width: 420px` (centered) so it doesn't dominate.

### 6. Colophon
- **Layout:** 3-column grid `1.4fr 1fr 1fr`, 32px gap, 22px top padding, thick 1.5px ink top border.
- **Each column:**
  - h5: mono 10px caps 0.22em tracking, `--ink-mute`
  - Body: mono 11px, line-height 1.6, `--ink-soft`
  - `strong` highlights in `--ink`
- Third column ends with a hand-script signature: display-serif italic 28px "Akesha" in `--ink`.

### 7. Edge marginalia
- **Position:** absolute, `top: 56px; right: -8px`, rotated 90deg from top-right origin.
- **Style:** mono 9.5px caps, 0.3em tracking, `--ink-mute`. Content: "No Two Alike · Storyboard v1.0 · Five-Moment Framework · 2.39:1 · 26 sec".

---

## Design tokens

### Colors
```
--paper:        #f0e8d8   (page background base)
--paper-deep:   #e6dcc6   (cards / call-outs)
--paper-edge:   #d8cdb3   (currently unused, reserve)
--ink:          #1a1f33   (primary text, primary borders)
--ink-soft:     #3a4055   (secondary text)
--ink-mute:     #6b6a5e   (tertiary text, labels)
--amber:        #b87a2b   (accent — frame number, beat markers, dialogue rule)
--amber-deep:   #8a5818   (italicized highlight words, prompt labels)
--crimson:      #8a2f2a   (eyebrow dot only)
--slug:         #0d0f18   (slug bar background)
--grid:         #c9bfa4   (dashed/thin dividers)

# Domain colors (CliftonStrengths palette in frame 04)
--d-influence:  #c2452f
--d-execute:    #5b6cb8
--d-relate:     #4b8a4f
--d-strategy:   #6a3f7a
```

### Page background
Layered radial gradients on top of `--paper`, plus a multiply-blended SVG fractal-noise texture (paper grain) applied via `::before` on `.page` at 6% opacity, 180×180px tile.

### Typography
| Role | Family | Notes |
|---|---|---|
| Display | `Instrument Serif` | Editorial wordmark, section heads, titles. Italic variant used for accent words. |
| Body | `Newsreader` | Action descriptions, dialogue, beat descriptions. |
| Mono | `JetBrains Mono` | All metadata, slugs, labels, eyebrows, captions. |

Load via Google Fonts:
```
https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@400;500;700&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;1,6..72,400&display=swap
```

Type scale (px):
- Wordmark: 112 (84 at <1080px)
- Section h2: 44
- Display headings: 22 / 26 / 38
- Body action: 15
- Body dialogue: 14
- Mono labels: 9.5–11
- Mono eyebrows: 10 (0.22em letter-spacing)

### Spacing
- Page padding: 56px × 56px × 120px (36×28×80 at <1080px)
- Section gap: 48px top, 18px bottom, with 10px padding-bottom on borders
- Card padding: 16×18px body, 9×12px slug bars
- Grid gaps: 28px (shot board), 22px (reel), 32px (strip), 14px (arc track)

### Borders & shadows
- Card border: `1px solid var(--ink)`
- Card shadow stack: `2px 3px 0 rgba(26,31,51,0.08), 0 14px 28px -16px rgba(26,31,51,0.25)` (offset hard shadow + soft drop)
- Section borders: `1.5px solid var(--ink)` (heavy), `1px solid var(--grid)` (light), `1px dashed var(--grid)` (dividers)
- No border-radius anywhere — sharp rectangles only.

---

## Interactions & behavior
- The page is **mostly static**. No state, no JS required.
- The three video iframes (YouTube embeds) are the only dynamic elements; they handle their own player state.
- Hover states are not designed for this document — it's a print-style read.
- Responsive breakpoints:
  - **≤1080px:** page padding tightens; shot-board and reel grids collapse to single column; strip → 2 columns then 1; wordmark shrinks to 84px; arc-track gaps tighten; 9:16 short caps at 420px wide.
  - **≤720px:** arc-track becomes 2-col, removes the connecting line, beats left-align; strip → 1 column.

---

## State management
None. Pure markup + styles.

---

## Embedded videos
Three YouTube embeds with `rel=0&modestbranding=1`:
1. **Take 01 — Final cut (16:9):** `https://www.youtube.com/embed/84SfOiKOclc`
2. **Take 02 — Vertical (9:16):** `https://www.youtube.com/embed/kzujo43tnEg`
3. **Take 03 — Reference (16:9):** `https://www.youtube.com/embed/qTeWaYpnTkI`

All use `loading="lazy"`, full allow list, `strict-origin-when-cross-origin` referrer policy, and `allowfullscreen`.

---

## Assets
All in `assets/`:
| File | Purpose | Source aspect |
|---|---|---|
| `character-sheet.jpg` | Charchip portrait of Akesha | 4:5 portrait |
| `frame-01-establish.jpg` | Frame 1 — wide of campus through windows | Crop of hero image |
| `frame-02-hero.jpg` | Frame 2 — Akesha at her desk | Crop of hero image |
| `frame-03-medium.jpg` | Frame 3 — gesturing 3/4 angle | Top of triptych |
| `frame-05-ecu.jpg` | Frame 5 — extreme close-up | Middle of triptych |
| `frame-06-hands.jpg` | Frame 6 — hands meeting (B-roll) | Middle strip of composite |
| `frame-07-ots.jpg` | Frame 7 — over-the-shoulder | Bottom of triptych |
| `frame-08-wide.jpg` | Frame 8 — wide pullback | Crop of hero image |

Frame 4 has **no image asset** — its visual is built entirely in CSS as a fake laptop-screen dashboard.

All character imagery was generated externally (Nano Banana for the character sheet, Runway Gemini 3 Pro for the hero and triptych shots) and then cropped into 2.39:1 anamorphic frames.

---

## Files
- `storyboard.html` — the source document (single file, no external CSS/JS dependencies other than Google Fonts and the YouTube iframe embeds)
- `assets/*` — all source images
