# Active Context

## Current Focus

**Memory Bank initialization** — establishing project documentation for AI session continuity.

## Recent Changes

- Created `.cursor/rules/memory-bank.mdc` — Cursor rule enforcing Memory Bank workflow
- Initialized all 6 core Memory Bank files in `memory-bank/`
- Created empty `memory-bank/` directory structure

## Active Decisions

- Using `.cursor/rules/` (modern Cursor rules) instead of legacy `.cursorrules` for project intelligence
- Memory Bank content derived from README and codebase exploration at init time
- APISIX remains the documented default gateway (Kong as alternative)

## Next Steps

1. Confirm Memory Bank content accuracy with project owner
2. Begin feature work or customization as directed
3. Update `activeContext.md` and `progress.md` after significant changes
4. Consider scaffolding `.env` files from examples if not yet configured locally

## Open Questions

- Is the root package name `ai-agent-be` intentional, or should it align with `nest-turbo-starter`?
- Which gateway is actively used in this environment — APISIX or Kong?
- Are Kafka consumers planned for near-term activation (currently commented out)?

## Working Assumptions

- Project is a starter template, not a deployed production system yet
- Windows dev environment (user workspace path on win32)
- No `.env` files committed; setup still required before running services
