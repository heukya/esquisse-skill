# esquisse-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Multi-Agent](https://img.shields.io/badge/Agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini-black)](#install)
[![Korean Docs](https://img.shields.io/badge/Docs-%ED%95%9C%EA%B5%AD%EC%96%B4-green)](docs/README.ko.md)

**Stop burning AI credits on the wrong first draft.**
`esquisse` pauses for 10 seconds to show a 15 to 20 line rough sketch before your AI builds anything big.
No jargon wall, no 10-turn interview. Just check the bones, spot the traps, and say `GO`.

In art and architecture, an *esquisse* is the fast thumbnail sketch professionals draw before committing to a full build. Non-experts working with AI often skip straight to execution and pay for it in broken layouts, hallucinated assets, and wasted tokens. This skill gives everyone that habit automatically.

## How It Compares

| Skill | Role | Style |
| :--- | :--- | :--- |
| `superpowers:brainstorming` | Upstream ideation and requirements | Multi-turn interview -> formal design spec |
| **`esquisse`** | **Pre-production blockout & cost gate** | **1-screen sketch -> `GO` -> Stage 1 only** |

They pair cleanly: `brainstorm -> esquisse -> build`.

## Install
### One-Line Install (skills.sh)
```bash
npx skills add heukya/esquisse-skill
```

### Claude Code Plugin Marketplace
```bash
claude plugin marketplace add heukya/esquisse-skill
claude plugin install esquisse@heukya-skills
```
### Claude Code
```bash
git clone https://github.com/heukya/esquisse-skill.git ~/.claude/skills/esquisse
```

### Cursor / Codex / Gemini / Other Agents
Copy `SKILL.md` into your agent's skill directory or paste it into your project instructions/rules file (for example, `.cursor/rules/esquisse.md`).

## What You Get (1 Screen, 4 Blocks)

1. **What We Have** - `Have` / `Missing` / `Placeholder` inputs so the AI stops imagining assets that do not exist.
2. **Rough Sketch** - Domain-matched structure: `1U` + `70/20/10` balance for Visual/3D/UI/Video, or a crisp 3 to 5 line flow/section map for Code/Docs/Decks/Workflows.
3. **Top Traps & Stage 1 Check** - 2 to 3 likely failure points plus Stage 1 scope and 1 verifiable Pass Gate (later stages stay deferred until Stage 1 passes).
4. **Go or Tweak?** - One short approval line before executing **Stage 1 only** (read-only before `GO`).

## Examples

- [01 - Neighborhood Bakery Booking Page](examples/01-web-app-landing.md) (Scope creep blocked before coding)
- [02 - 3D Boss Arena Map](examples/02-visual-3d-arena.md) (Missing assets, ratios, and readability caught early)
- [03 - Executive Strategy Deck](examples/03-strategy-deck.md) (3 to 5 line slide map with zero fake numbers)

## Contributing & Changelog

- See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Release history lives in [CHANGELOG.md](CHANGELOG.md).

## License

MIT License. See [LICENSE](LICENSE).
