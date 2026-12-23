# slide-poster-layout

An Agent Skill that brings Apple HIG structural layout discipline to fixed-canvas visuals: PowerPoint decks, Google Slides, Keynote, HTML presentations, posters, event fliers, and one-pagers.

Works with Claude Code, Antigravity, Cursor, Codex, and any agent that supports the [Agent Skills](https://agentskills.io) format.

## Install

Install globally across your coding agents with one command:

```bash
npx skills add jesseoha/slide-poster-layout -g
```

Or install for a single project:

```bash
npx skills add jesseoha/slide-poster-layout
```

### Manual Install

Copy `skills/slide-poster-layout` into your agent's skills directory (for example `~/.agents/skills/`, `~/.claude/skills/`, or `~/.gemini/config/skills/`).

## What It Enforces

1. **One Canvas, One Focal Point**: A clear 3-tier visual hierarchy (Anchor, Support, Metadata) plus 6 slide/poster archetypes so decks never repeat the same layout more than twice in a row.
2. **40% to 55% Negative Space**: Grouping through proximity and whitespace before boxes, borders, or dividers.
3. **Exact Canvas Specs and Safe Margins**: Concrete dimensions and safe boxes for 16:9 PowerPoint (`13.333" x 7.5"`), A4 print (`+ 3mm` bleed), 4:5 social (`1080 x 1350`), and 9:16 WhatsApp Status/Reels (`1080 x 1920` with top/bottom overlay clearance), with strictly horizontal text.
4. **Typography Scale and PowerPoint Font Safety**: Maximum 2 typefaces, 1.5x to 2x scale jumps, projection-safe minimums, cross-platform system font defaults + 15% width buffers for editable `.pptx` files, and 3-meter / 1-meter / close-up poster readability tiers.
5. **60-30-10 Color Restraint and WCAG Contrast**: Measurable `4.5:1` body / `3:1` large contrast targets, photography scrims, and explicit text labels alongside status colors.
6. **Executive Chart, Flywheel, and Table Clarity**: Action titles that state the takeaway, direct data labeling instead of legends, muted baseline series, and compact horizontal-header tables.
7. **Mandatory Render-and-Inspect Gate**: Requires rendering `.pptx` or HTML outputs to PNG and visually inspecting every page for overflow, overlap, and safe-margin symmetry before shipping.

## When to Use It

Ask your agent to design, build, or audit:
- PowerPoint, Google Slides, Keynote, and HTML decks
- Executive presentations and training decks
- Event posters, conference fliers, and print one-pagers
- Infographics and single-page visual summaries

## License

MIT
