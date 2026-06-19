# claude-app

This repository ships the **[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** design-intelligence suite as a set of **Claude Code skills**, installed under [`.claude/skills/`](.claude/skills/). Any Claude Code session opened on this repo will auto-discover and can invoke them.

## Installed skills

| Skill | Purpose |
|-------|---------|
| **ui-ux-pro-max** | Searchable design system — 67 styles, 161 color palettes, 57 font pairings, 99 UX guidelines, 25 chart types across 15+ stacks. BM25 search over CSV data. |
| **design** | Logo, icon, CIP and social-photo design routing + prompt engineering. |
| **design-system** | Design-token architecture (primitive/semantic/component) + slide generation. |
| **brand** | Brand guidelines, voice/messaging frameworks, asset & logo usage rules. |
| **ui-styling** | Tailwind / shadcn-ui helpers, theming, accessibility, plus bundled canvas fonts. |
| **slides** | Slide layout patterns, copywriting formulas, HTML slide templates. |
| **banner-design** | Banner sizes and style guidance. |

## Prerequisites

The `ui-ux-pro-max` (and some other) skills run Python helper scripts. Only the
standard library is used — no `pip install` required.

```bash
python3 --version   # 3.8+
```

## Usage

In a Claude Code session, just describe the design task and the relevant skill
activates automatically, e.g.:

- "Build a landing page for a SaaS product"
- "Recommend a color palette and font pairing for a fintech dashboard"
- "Review this component for accessibility and UX issues"

You can also run the `ui-ux-pro-max` engine directly:

```bash
# Full design-system recommendation (style + colors + typography + effects)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "saas fintech dashboard" --design-system -p "My App"

# Search a single domain (style | color | typography | ux | chart | landing | product | google-fonts)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "glassmorphism dark mode" --domain style

# Stack-specific guidance (react | nextjs | vue | svelte | swiftui | react-native | flutter | tailwind | shadcn | ...)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "list performance" --stack react
```

See [`.claude/skills/ui-ux-pro-max/SKILL.md`](.claude/skills/ui-ux-pro-max/SKILL.md)
for the full workflow and the priority-ordered UX quick reference.

## Credits & license

UI/UX Pro Max is created by [NextLevelBuilder](https://uupm.cc) and distributed
under the MIT License (see [`LICENSE`](LICENSE)). This repository vendors the
skill content for use with Claude Code.
