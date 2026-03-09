# LCF SermonDB — Tech Stack

> Living summary of the full architecture and tech stack.

---

## Architecture

**3-Layer Pattern** (per `AGENTS.md`):
1. **Directives** (`directives/`) — SOPs in Markdown
2. **Orchestration** — AI agent decision-making layer
3. **Execution** (`execution/`) — Deterministic Python scripts

## Languages & Runtimes
- **Python 3.x** — Execution scripts

## Infrastructure
- **Git / GitHub** — Version control (repo: `chrshowe/LCF_SermonDB`)

## Key Files
| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent instructions (mirrored to `CLAUDE.md`, `GEMINI.md`) |
| `milestone.md` | Changelog and key summary |
| `Backlog.md` | Upcoming work and ideas |
| `TechStack.md` | This file — architecture reference |
| `.env` | Environment variables and secrets |
| `.gitignore` | Git exclusion rules |

## Dependencies
- TBD (will be documented as scripts are added)
