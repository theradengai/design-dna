#  design-compiler

Turn implicit design intent into explicit, enforceable, auditable specs.

## The Problem

AI coding has a design consistency problem. You nail the first page. Then page 2 drifts. By page 5, you have 4 different grays, 3 font sizes that shouldn't exist, and components that look like cousins instead of siblings.

The root cause: design intent stays in your head, but every AI session starts blank.

## What This Does

`/design-dna` extracts design tokens from **any source** and generates a `DESIGN.md` — the single source of truth that every future session follows.

### Four Extraction Sources

| Source | When to Use |
|--------|-------------|
| **Your own code** | Built a page you love, need 10 more that match |
| **Open-source repo** | Like the UI of an open-source project, want just the style |
| **Live website URL** | Saw a site with great design, want to reverse-engineer its visual language |
| **Local HTML files** | Have saved pages, exported prototypes, or HTML templates |

### What It Extracts

- **Colors** — clusters values into roles (primary, surface, text, semantic), flags drift
- **Typography** — maps fonts to roles, extracts the type scale, spots inconsistencies
- **Spacing** — identifies base unit and scale, flags grid-breaking outliers
- **Components** — inventories every reusable component with variants and file paths
- **Layout** — border radius, shadows, breakpoints, max-widths
- **Motion** — transitions, animations, easing curves

### What It Outputs

- `DESIGN.md` — the living spec, with tokens, component inventory, consistency rules
- Visual preview page (HTML) — color swatches, type specimens, component mockups
- CSS/Tailwind token files — ready to drop into your project

### Multi-System Detection

Real projects often have multiple frontends: an admin dashboard, a marketing site, a user portal. They share brand colors but differ in density, typography, and motion.

`/design-dna` auto-detects sub-systems by scanning monorepo structure, route groups, directory boundaries, and config files. For multi-system projects, it generates shared foundations at the top and system-specific overrides in separate sections.

## Three Modes

| Mode | Trigger | What It Does |
|------|---------|-------------|
| **Extract** | No `DESIGN.md` exists | Scans code/URL/HTML → generates `DESIGN.md` |
| **Enforce** | `DESIGN.md` exists + files provided | Audits files against spec, reports violations per sub-system |
| **Update** | `DESIGN.md` exists + "update" | Finds new patterns, proposes additions to the system |

## Scenes It Covers

- **Built a page you love, need 10 more that match** — AI sessions have no memory. Extract once, enforce forever.
- **Open-source UI looks great, want just the style** — Clone the repo, extract its design DNA, apply to your own project.
- **Saw a website with killer design** — Give the URL, Playwright extracts computed styles, you get a usable spec.
- **Inherited a codebase with no design docs** — Run extract, get instant documentation of what exists.
- **Admin + marketing + portal in one repo, all drifting** — Auto-detects sub-systems, documents each separately.
- **Team growing, new devs writing pages that "feel off"** — DESIGN.md becomes the onboarding doc for visual consistency.
- **6 months in, early pages and new pages diverged** — Update mode catches drift and proposes corrections.
- **Multiple projects need unified brand** — Extract from one, apply to many.

## Install

```bash
# Clone and symlink globally (recommended — stays updated with git pull)
git clone https://github.com/theradengai/design-dna.git
ln -s $(pwd)/design-dna ~/.claude/skills/design-dna

# Or copy directly
mkdir -p ~/.claude/skills/design-dna
cp design-dna/SKILL.md ~/.claude/skills/design-dna/SKILL.md
```

## Usage

```
# Extract design system from current project
/design-dna

# Extract from a live website
/design-dna https://example.com

# Extract from an open-source repo you cloned
/design-dna /path/to/cloned/repo

# Extract from local HTML files
/design-dna ./saved-page.html

# Audit files against existing DESIGN.md
/design-dna src/components/

# Update DESIGN.md with new patterns
/design-dna update
```

## Example Output

### Enforce Mode
```
DESIGN AUDIT — 15 files checked against DESIGN.md
Resolved against 2 sub-systems: Admin (8 files), Marketing (7 files)

VIOLATIONS:
  [Admin] src/admin/Card.tsx:14       color #2a2a2a not in Admin tokens
  [Marketing] src/landing/page.tsx:42  font-size 15px not in Marketing type scale

CROSS-SYSTEM WARNINGS:
  src/admin/Hero.tsx:6  uses Marketing-specific --color-bg-hero in Admin context

Score: 12/15 files fully compliant
```

## How It Works

1. **Source Detection** — Determine input: local code, URL, HTML, or external repo
2. **Phase URL/HTML** — (If URL/HTML) Extract computed styles via Playwright or parsing
3. **Phase 0** — Detect sub-systems (monorepo, route groups, directory boundaries)
4. **Phase 1** — Deep scan per system (colors, fonts, spacing, components, layout, motion)
5. **Phase 2** — Analyze & deduplicate (cluster similar values, identify roles, flag drift)
6. **Phase 3** — Confirm findings with user
7. **Phase 4** — Generate `DESIGN.md` (single or multi-system template)
8. **Phase 5** — Wire up enforcement (update `CLAUDE.md`, offer token files + preview HTML)

## Philosophy

- **Extract, don't impose.** The system comes from your code, not our preferences.
- **Frequency = intent.** The most-used value is the intended value.
- **Different is not wrong.** Admin using 14px while Marketing uses 16px is intentional.
- **Path is identity.** File path determines which sub-system's rules apply.
- **Components are first-class.** The inventory matters as much as the color tokens.

## Engineering Discipline

Inspired by [superpowers](https://github.com/obra/superpowers), design-dna enforces workflow rigor through three mechanisms:

**Hard Gates** — Non-negotiable checkpoints that prevent skipping steps. You can't generate DESIGN.md without completing the scan. You can't audit without an existing DESIGN.md. You can't declare "done" without verification evidence.

**Verification Protocol** — No completion claims without fresh evidence. Every phase must produce countable, reviewable output (token counts, file lists, preview pages) before moving forward.

**Rationalization Prevention** — A table of common shortcuts the AI might try to take ("this color is close enough", "this component is too small to audit") with explicit rebuttals. Prevents the AI from talking itself out of thoroughness.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI)
- For URL extraction: Playwright MCP plugin (`@anthropic-ai/claude-code-playwright`)

## Compatibility

Works with any frontend stack:
- React / Next.js / Vue / Svelte / Astro
- Tailwind CSS / CSS Modules / styled-components / vanilla CSS
- shadcn/ui / Radix / MUI / Ant Design / custom components
- Monorepos (Turborepo, Nx, pnpm workspaces, Lerna)

## Related Skills

| Skill | When to Use |
|-------|-------------|
| `/design-consultation` | Build a design system from scratch (no existing code) |
| `/design-review` | Visual QA on a live site |
| `/web-design-guidelines` | Audit against Vercel's Web Interface Guidelines |
| `/react-best-practices` | React/Next.js performance optimization |

## License

MIT
