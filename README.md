# keynote-poster-layout

An Agent Skill that brings Apple Keynote clarity and Human Interface Guidelines (HIG) structural layout discipline to fixed-canvas visuals: presentation slides, executive decks, posters, event fliers, and one-pagers.

Works with Claude Code, Antigravity, Cursor, Codex, and any agent that supports the [Agent Skills](https://agentskills.io) format.

## Install

Install globally across your coding agents with one command:

```bash
npx skills add jesseoha/keynote-poster-layout -g
```

Or install for a single project:

```bash
npx skills add jesseoha/keynote-poster-layout
```

### Manual Install

Copy `skills/keynote-poster-layout` into your agent's skills directory (for example `~/.agents/skills/`, `~/.claude/skills/`, or `~/.gemini/config/skills/`).

## What It Enforces

1. **One Canvas, One Focal Point**: A clear 3-tier visual hierarchy (Anchor, Support, Metadata) that passes the 2-second squint test.
2. **40% to 55% Negative Space**: Grouping through proximity and whitespace before boxes, borders, or dividers.
3. **Strict Grids and Safe Margins**: 12-column alignment rails, 6% to 8% projection-safe margins on 16:9 slides, 8% safe margins (+ 3mm print bleed) on posters and fliers, and strictly horizontal text.
4. **Typography Scale and Copy Budgets**: Maximum 2 typefaces, 1.5x to 2x scale jumps between tiers, projection-safe font minimums (36pt to 64pt headlines, 18pt+ body), and 3-meter / 1-meter / close-up poster readability tiers.
5. **60-30-10 Color Restraint**: Dominant ground (60%), structure (30%), single high-contrast accent (10%) with verified contrast over photography.
6. **Executive Chart, Flywheel, and Table Clarity**: Action titles that state the takeaway, direct data labeling instead of legends, muted baseline series, and compact horizontal-header tables.

## When to Use It

Ask your agent to design, build, or audit:
- Executive presentation decks and pitch slides
- Training decks and keynote visuals
- Event posters, conference fliers, and print one-pagers
- Infographics and single-page visual summaries

## License

MIT
