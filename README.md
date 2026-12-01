# Incremental Implementation

A standalone Kimi skill plugin for implementing features and refactors through small, working vertical slices. It emphasizes per-slice verification, bounded scope, safe defaults, and rollback-friendly changes without taking over the user's Git workflow.

## Included

- `skills/incremental-implementation/SKILL.md`: the complete Kimi workflow
- `skills/incremental-implementation/references/shared/definition-of-done.md`: the bundled project-wide completion checklist
- `locales/zh-CN.json`: fully translated Simplified Chinese interface copy
- `ATTRIBUTION.md`: exact upstream commit and porting changes
- `LICENSE`: the complete upstream MIT license

No MCP server, executable helper, hook, setup script, external skill, or dependency installation is required.

## Install as a skill

Copy the complete `skills/incremental-implementation/` directory, including `references/`, to one of these locations:

- Kimi user skills: `~/.kimi-code/skills/incremental-implementation/`
- Portable user skills: `~/.agents/skills/incremental-implementation/`
- Current project: `.kimi-code/skills/incremental-implementation/`
- Portable current project: `.agents/skills/incremental-implementation/`

Ensure `SKILL.md` is directly inside the installed `incremental-implementation/` directory. If the runtime provides `${KIMI_SKILL_DIR}`, use it as the installed skill directory when resolving `references/shared/definition-of-done.md`.

After installation, invoke it explicitly with `/skill:incremental-implementation` or ask Kimi to implement a feature or refactor in verified vertical slices.

## Example requests

- Implement this feature as thin vertical slices and verify each slice with the repository's existing commands.
- Break this refactor into small reversible changes without committing or pushing anything.
- Pick up the next planned task, keep the first increment to the API only, and report all checks.

## Safety and limits

The skill never commits or pushes automatically. Those actions require an explicit user request. It uses the project's existing verification stack and does not install dependencies automatically. If tests, build tools, or runtime checks are unavailable, the limitation must be reported rather than treated as a pass.

See [ATTRIBUTION.md](ATTRIBUTION.md) for provenance and [LICENSE](LICENSE) for licensing.
