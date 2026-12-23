---
name: slide-poster-layout
description: "Structural layout and visual hierarchy rules for fixed-canvas visuals: PowerPoint decks, Google Slides, Keynote, HTML presentations, posters, event fliers, and one-pagers. Enforces one-idea-per-canvas hierarchy, 40-55% negative space, exact canvas/safe-zone specs, PowerPoint font-safety, layout variety, WCAG contrast, executive chart/flywheel clarity, and a mandatory render-and-inspect gate. Use when designing or auditing slides, decks, posters, fliers, or infographics."
---

# Slide and Poster Layout

Structural layout and visual hierarchy rules for fixed-canvas deliverables (PowerPoint, Google Slides, Keynote, HTML decks, posters, event fliers, and one-pagers), bringing HIG-grade visual clarity and restraint to non-scrolling canvases. Apply every rule below when designing or auditing a canvas; treat any violation as a finding with a concrete fix.

## 1. One Canvas, One Focal Point

- **Single takeaway**: Every slide or poster carries one primary idea and one unmistakable focal point (hero visual, headline, or key chart). Split competing ideas onto separate slides.
- **Three-tier hierarchy (the squint test)**:
  1. **Anchor (Level 1)**: Headline, hero visual, or headline KPI. Largest scale and highest contrast; readable first from across a room.
  2. **Support (Level 2)**: Chart, flywheel, 3 to 4 short bullets, or core event details (date, time, venue).
  3. **Metadata (Level 3)**: Source attribution, slide number, footnote, or organizer line. Quiet, small, anchored to a margin.
- **Layout variety (no bullet fatigue)**: Rotate across 6 proven archetypes and never repeat the exact same layout more than 2 slides in a row:
  1. **Hero / Section Divider**: Big headline + short subhead on generous negative space.
  2. **Big KPI + Context**: One oversized focal metric paired with 2 to 3 supporting lines or sparkline.
  3. **2-Column Split / Before-After**: Visual or comparison on one side, concise takeaway on the other.
  4. **Action Chart + Callout**: One chart taking ~65% of the content zone + a single-sentence insight callout.
  5. **Process / Flywheel**: 3 to 5 numbered stages or circular loop with concise labels.
  6. **Compact Comparison Table**: Max 4 to 5 columns and 5 to 6 rows with horizontal headers and tabular numbers.

## 2. Negative Space and Grouping

- **40% to 55% breathing room**: Leave at least 40% of the canvas open. Open space creates focus and signals executive polish; never fill empty corners with decorative icons, shapes, or filler text.
- **Whitespace before boxes**: Group related items by proximity first. Reach for card containers or hairline rules only when proximity alone cannot separate peer groups.
- **Reading order**: Anchor the eye at top-leading (or dead-center for hero title slides and announcement posters) and lead cleanly down-trailing without zigzagging.

## 3. Canvas Dimensions, Grids, and Safe Margins

Lock every element to a shared column grid (12-column for 16:9 slides; 6- or 12-column for posters/fliers) and keep all text, charts, and logos strictly inside the safe box:

| Format | Exact Canvas Size | Safe Margins (All Text & Logos) | Extra Notes |
| :--- | :--- | :--- | :--- |
| **16:9 Slides (`.pptx` / Google Slides / HTML)** | `13.333" x 7.5"` (`1920 x 1080` px) | `0.8"` left/right, `0.55"` top/bottom (`6%` to `8%`) | Never mix up 4:3 (`10" x 7.5"`) with 16:9 widescreen. |
| **Print Poster / Flier (A4)** | `210 x 297 mm` (`2480 x 3508` px at 300 DPI) | `16 mm` (`~8%`) inner safe margin | Extend full-bleed background `3 mm` past trim edge. |
| **Social / WhatsApp Chat (4:5)** | `1080 x 1350` px (render at `2x` = `2160 x 2700`) | `88 px` (`~8%`) all sides | Ideal for mobile feed and WhatsApp chat thumbnails. |
| **WhatsApp Status / Reels / Stories (9:16)** | `1080 x 1920` px (render at `2x` = `2160 x 3840`) | `88 px` sides, `168 px` top, `228 px` bottom | Extra top/bottom clearance prevents OS/app profile and reply bars from covering text. |

- **Horizontal text only**: Set all titles, labels, badges, and table headers horizontally. Never rotate, slant, or stack text vertically.

## 4. Typography Scale, PowerPoint Font Safety, and Copy Budgets

- **Maximum 2 typefaces**: Pair one display face (optional) with one clean body sans, or use one strong typeface family across weights.
- **PowerPoint font-substitution guardrail**: For editable `.pptx` files shared across Windows and Mac teams, default to universal system fonts (`Segoe UI`, `Aptos`, `Calibri`, `Arial`, `Georgia`) and leave a **15% horizontal width buffer** on every text box so metric differences never cause unexpected line wraps or collisions. Reserve custom web/Google fonts for rendered PNG, PDF, or HTML outputs.
- **Distinct scale jumps**: Separate hierarchy levels by at least `1.5x` to `2x` in size plus weight contrast so the eye never guesses what to read first.
- **Slide legibility**:
  - Headline: `32pt` to `54pt` (up to `64pt` on title/hero slides).
  - Body / labels: `18pt` to `24pt` minimum (never smaller than `14pt` except quiet footers).
  - Copy cap: At most 3 to 4 short points per slide, 6 to 10 words each. Move dense prose to speaker notes or a separate handout.
- **Poster and flier distance rule**:
  - At 3 meters: Event title / primary hook and hero visual must read instantly.
  - At 1 meter: Date, time, venue, and call to action must scan in under 3 seconds.
  - Close up: Supporting details, registration link/QR, and organizer credit.

## 5. Color Restraint (60-30-10) and WCAG Contrast

- **60% ground**: Clean dominant canvas (crisp off-white, deep charcoal, or brand primary).
- **30% structure**: Primary typography, secondary surfaces, and muted supporting copy.
- **10% accent**: One high-contrast brand accent reserved strictly for the focal metric, key callout, or call to action.
- **Measurable contrast**: Meet **WCAG AA minimum `4.5:1`** for body text and **`3:1`** for large headlines (`>= 24pt`). Over photography, always apply a gradient scrim (at least `rgba(0,0,0,0.55)` on dark text overlays) rather than raw text over busy imagery.
- **Never color alone**: Always pair status colors (red/amber/green) with an explicit word or label so colorblind viewers and grayscale printouts read cleanly.

## 6. Executive Charts, Flywheels, and Tables

- **Action titles**: State the insight in the slide title (for example, "North West Volume Reached 94% of H1 Target"), not a generic topic label ("North West Volume").
- **Direct labeling**: Place values and series labels directly on bars, lines, or flywheel nodes so readers never bounce back and forth to a separate legend.
- **Highlight the signal**: Mute baseline series in neutral tones and color only the target series or variance in the accent color.
- **Compact tables**: Keep slide tables to at most 4 to 5 columns and 5 to 6 rows with right-aligned tabular numbers (`tabular-nums`) and horizontal headers.

## 7. Mandatory Render-and-Inspect Gate (Completion Bar)

Never ship generated slides or posters from code alone. Before finishing, render the output to images and visually inspect every page:
- **For `.pptx`**: Convert to PDF (`soffice --headless --convert-to pdf`) then PNG (`pdftoppm -png -r 150`) and inspect every slide image.
- **For HTML slides / posters**: Render to PNG via headless Chrome at exact target dimensions and inspect the image directly.

Verify all seven items on the rendered pixels:
1. Zero text overflow, clipped footers, or overlapping boxes on any slide or poster.
2. Symmetrical outer safe margins respected on all four sides (including Status/Reels top/bottom clearance).
3. Exactly one focal idea per canvas with a clear 3-tier hierarchy and no more than 2 identical consecutive layouts.
4. At least 40% open negative space with zero decorative clutter and zero rotated text.
5. Distinct typographic scale jumps, PowerPoint-safe fonts (for `.pptx`), and projection/distance-safe sizes.
6. Disciplined 60-30-10 color split with WCAG AA contrast (`4.5:1` body / `3:1` large) and no color-only status.
7. Action-titled charts/flywheels with direct data labels and muted non-focal series.
