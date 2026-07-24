<h1 align="center">Design Compiler</h1>

<p align="center"><strong>The design system compiler for AI-built frontends.</strong></p>

<p align="center">
Extract the visual language already hidden in your product, compile it into an enforceable <code>DESIGN.md</code>, and audit every future AI-generated page against it.
</p>

<p align="center">
<a href="README.zh-CN.md">简体中文</a> · English
</p>

<p align="center">
<img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-v2.0-111111">
<img alt="License" src="https://img.shields.io/badge/license-MIT-111111">
<img alt="Output" src="https://img.shields.io/badge/output-DESIGN.md-111111">
</p>

---

AI can build a good-looking page. It cannot reliably remember **why** that page looks right.

Colors drift. Spacing changes. Components get reinvented. Marketing, admin, and product surfaces slowly become unrelated visual systems.

**Design Compiler turns implicit design intent into an explicit contract.**

```mermaid
flowchart LR
    A[Existing product<br/>Code · URL · HTML · Repo]
    B[Extract Design DNA<br/>Tokens · Components · Patterns]
    C[Compile DESIGN.md<br/>Rules · Inventory · Boundaries]
    D[Enforce<br/>Audit future UI changes]
    E[Evolve<br/>Accept intentional changes]

    A --> B --> C --> D --> E
    E -. update .-> C
```

> **Design DNA is the evidence. `DESIGN.md` is the contract. Design Compiler is the system that turns one into the other.**

## Quick start

```bash
npx skills add theradengai/design-compiler
```

Then run:

```text
/design-compiler
```

Design Compiler scans the current project, explains what it found, and compiles the result into `DESIGN.md` after confirmation.

## What makes it a compiler

This is not only a style extractor or a prompt that describes a screenshot.

| | Style extractor | Design Compiler |
|---|---|---|
| **Primary goal** | Reproduce a visual reference | Keep a real product visually coherent |
| **Input** | Screenshot or URL | Codebase, repo, URL, or HTML |
| **Core artifact** | Style description or JSON | Enforceable `DESIGN.md` |
| **Lifecycle** | Analyze → generate once | Extract → enforce → update |
| **Components** | Described visually | Inventoried with variants and file paths |
| **Multiple surfaces** | Usually flattened | Detects admin, marketing, portal, and shared foundations |
| **Verification** | Subjective similarity | File-level violations, counts, evidence, and audit results |

## What it compiles

- **Color** — roles, semantic colors, dark mode, near-duplicate drift
- **Typography** — font roles, type scale, weights, line height, letter spacing
- **Spacing** — base unit, scale, density, grid-breaking outliers
- **Components** — inventory, variants, states, implementation paths
- **Layout** — breakpoints, widths, grids, radius, borders, shadows
- **Motion** — durations, easing, transitions, animation patterns
- **System boundaries** — shared foundations plus surface-specific overrides
- **Consistency rules** — precise rules future agents can follow and audit

## Three modes

| Mode | Trigger | Result |
|---|---|---|
| **Extract** | No `DESIGN.md` exists | Discover the system and compile `DESIGN.md` |
| **Enforce** | `DESIGN.md` exists and files are provided | Audit files against the correct design system |
| **Update** | New intentional patterns appear | Evolve the spec without accepting accidental drift |

## Supported sources

| Source | Best for |
|---|---|
| **Current codebase** | Recovering the system already present in a product |
| **Cloned repository** | Studying or documenting an external frontend |
| **Live website URL** | Extracting computed visual output with Playwright |
| **Local HTML** | Compiling exported prototypes or static templates |

## Usage

```text
# Extract and compile the current project
/design-compiler

# Extract from a live website
/design-compiler https://example.com

# Extract from another local repository
/design-compiler /path/to/repository

# Extract from an HTML prototype
/design-compiler ./prototype.html

# Audit a directory against DESIGN.md
/design-compiler src/components/

# Evolve DESIGN.md from intentional recent changes
/design-compiler update
```

## Example audit

```text
DESIGN AUDIT — 15 files checked against DESIGN.md
Resolved systems: Shared (3), Admin (7), Marketing (5)

VIOLATIONS
  [Admin] src/admin/Card.tsx:14
    color #2a2a2a is not an Admin token
    closest: --color-text #e2e2e2

  [Marketing] src/landing/page.tsx:42
    font-size 15px is outside the Marketing type scale
    closest: body-sm 14px

CROSS-SYSTEM WARNING
  src/admin/Hero.tsx:6
    uses Marketing-only token --color-bg-hero

CLEAN
  12 files match their system rules

Score: 12/15 files fully compliant
```

See a complete example output in [`examples/DESIGN.example.md`](examples/DESIGN.example.md).

## Multi-system projects

Real products rarely have one flat visual language.

An admin dashboard may be compact and data-dense. A marketing site may be spacious and expressive. A customer portal may reuse the brand palette but need different component density.

Design Compiler detects those boundaries and compiles:

```text
DESIGN.md
├── Project architecture and file-to-system mapping
├── Shared foundations
│   ├── Brand colors
│   ├── Shared typography
│   └── Shared components
├── Admin overrides
├── Marketing overrides
├── Portal overrides
└── Cross-system rules
```

When auditing a file, its path determines which rules apply. A difference between two systems is not automatically treated as drift.

## Outputs

The primary artifact is:

- **`DESIGN.md`** — design tokens, component inventory, boundaries, rules, inconsistencies, and decision history

Optional outputs:

- **Visual preview HTML** — swatches, type specimens, spacing, and component examples
- **CSS or Tailwind tokens** — implementation-ready token definitions
- **Pre-commit checker** — warns when new values fall outside the compiled system
- **`CLAUDE.md` integration** — tells future sessions to read and obey `DESIGN.md`

## Engineering discipline

Design Compiler is intentionally strict.

- **Extract, do not impose.** Existing evidence comes before aesthetic preference.
- **Resolve the system first.** Never audit an Admin file against Marketing rules.
- **No completion without evidence.** Counts, file paths, diffs, or previews must support every completion claim.
- **Do not normalize intentional differences.** Cross-system variation can be correct.
- **Do not accept accidental drift as evolution.** New tokens require repeated evidence or explicit approval.

## Installation options

### Skills CLI

```bash
npx skills add theradengai/design-compiler
```

### Claude Code — manual install

```bash
git clone https://github.com/theradengai/design-compiler.git
ln -s "$(pwd)/design-compiler" ~/.claude/skills/design-compiler
```

Or copy the skill directly:

```bash
mkdir -p ~/.claude/skills/design-compiler
cp design-compiler/SKILL.md ~/.claude/skills/design-compiler/SKILL.md
```

## Requirements

- An agent that supports the Agent Skills format
- File-system access for codebase extraction
- Playwright tools for live-URL extraction

## Compatibility

Designed for:

- Claude Code, Cursor, Codex, and other Agent Skills-compatible coding agents
- React, Next.js, Vue, Svelte, Astro
- Tailwind CSS, CSS Modules, styled-components, vanilla CSS
- shadcn/ui, Radix, MUI, Ant Design, and custom component libraries
- Monorepos including Turborepo, Nx, and pnpm workspaces

## Migration from `design-dna`

The project was previously named **design-dna**.

- The canonical repository is now `theradengai/design-compiler`.
- The canonical skill command is now `/design-compiler`.
- The phrase **Design DNA** remains the name of the visual evidence extracted from a product.
- Existing local `/design-dna` installations continue to exist until you reinstall or rename their local skill directory.

```bash
# Remove or archive the old local installation, then reinstall
npx skills add theradengai/design-compiler
```

## Project structure

```text
design-compiler/
├── SKILL.md
├── README.md
├── README.zh-CN.md
├── examples/
│   └── DESIGN.example.md
└── LICENSE
```

## License

MIT
