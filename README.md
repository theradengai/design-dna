# design-dna

Reverse-engineer your design system from existing code. One command to extract colors, typography, spacing, components, and patterns into a `DESIGN.md` — then enforce consistency as you build.

## The Problem

You built a page you love with AI. Now you need 10 more pages that look the same. But every new session starts fresh — colors drift, spacing varies, components get reinvented. Your project has no single source of truth for its visual language.

## What This Does

`/design-dna` scans your existing frontend code and outputs a complete `DESIGN.md`:

- **Colors** — clusters hex values into roles (primary, surface, text, semantic), flags drift
- **Typography** — maps fonts to roles, extracts the type scale, spots inconsistencies
- **Spacing** — identifies base unit and scale, flags grid-breaking outliers
- **Components** — inventories every reusable component with variants and file paths
- **Layout** — border radius, shadows, breakpoints, max-widths
- **Motion** — transitions, animations, easing curves

### Multi-System Detection

Real projects often have multiple frontends: an admin dashboard, a marketing site, a user portal. They share brand colors but differ in density, typography, and motion.

`/design-dna` automatically detects sub-systems by:
1. Scanning monorepo structure, route groups, and directory boundaries
2. Fingerprinting color/font usage per subtree
3. Classifying the project shape (single / multi-system / independent)

For multi-system projects, it generates a structured `DESIGN.md` with shared foundations at the top and system-specific overrides in separate sections.

## Three Modes

| Mode | Trigger | What It Does |
|------|---------|-------------|
| **Extract** | No `DESIGN.md` exists | Scans code → generates `DESIGN.md` |
| **Enforce** | `DESIGN.md` exists + files provided | Audits files against spec, reports violations per sub-system |
| **Update** | `DESIGN.md` exists + "update" | Finds new patterns, proposes additions to the system |

## Install

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Global install (all projects)
cp SKILL.md ~/.claude/skills/design-dna/SKILL.md

# Or clone and symlink (recommended for staying updated)
git clone https://github.com/theradengai/design-dna.git
ln -s $(pwd)/design-dna ~/.claude/skills/design-dna
```

## Usage

```
# Extract design system from current project
/design-dna

# Audit specific files against DESIGN.md
/design-dna src/components/

# Update DESIGN.md with new patterns
/design-dna update
```

## Example Output

### Single System
```
DESIGN AUDIT — 12 files checked against DESIGN.md

VIOLATIONS:
  src/components/Card.tsx:14  color #2a2a2a not in token table (closest: --color-text #1a1a1a)
  src/app/page.tsx:42         font-size 15px not in type scale (closest: body-sm 14px)

CLEAN:
  src/components/Button.tsx   all values match DESIGN.md
  src/components/Input.tsx    all values match DESIGN.md

Score: 10/12 files fully compliant
```

### Multi-System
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

1. **Phase 0** — Detect sub-systems (monorepo, route groups, directory boundaries, config files)
2. **Phase 1** — Deep scan per system (colors, fonts, spacing, components, layout, motion)
3. **Phase 2** — Analyze & deduplicate (cluster similar values, identify roles, flag drift)
4. **Phase 3** — Confirm findings with user
5. **Phase 4** — Generate `DESIGN.md` (single or multi-system template)
6. **Phase 5** — Wire up enforcement (update `CLAUDE.md`, offer token file generation)

## Philosophy

- **Extract, don't impose.** The system comes from your code, not our preferences.
- **Frequency = intent.** The most-used value is the intended value.
- **Different is not wrong.** Admin using 14px while Marketing uses 16px is intentional.
- **Path is identity.** File path determines which sub-system's rules apply.
- **Components are first-class.** The inventory matters as much as the color tokens.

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
