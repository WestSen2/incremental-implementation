# Attribution

## Upstream source

- Project: `addyosmani/agent-skills`
- Original author: Addy Osmani
- Original files: `skills/incremental-implementation/SKILL.md` and `skills/incremental-implementation/references/shared/definition-of-done.md`
- Exact source commit: `e997ac5b9a74eab332d5e9793bb38a38c8cfdd74`
- Commit-pinned source: https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74/skills/incremental-implementation
- Upstream copyright: Copyright (c) 2025 Addy Osmani
- Upstream license: MIT, reproduced in full in `LICENSE`

## Kimi port

Kimi port by WestSen2. The plugin manifest and skill scaffold were generated through the Kimi plugin scaffold, then the upstream workflow and shared reference were adapted for a self-contained Kimi skill.

Changes from the pinned source:

- Retained only the portable `name` and `description` skill frontmatter.
- Replaced the upstream automatic commit step with implement, test, verify, review, and next-slice steps.
- Made every commit and push conditional on an explicit user request, with no implied authorization from implementation requests.
- Removed cross-skill dependencies by bundling and adapting the shared Definition of Done at its original relative reference path.
- Inlined verification-stack discovery guidance and completion requirements that previously referred to other skills.
- Updated checklists and rationalizations so uncommitted verified work is valid and no automatic Git mutation is expected.
- Added this attribution, standalone installation guidance, complete localization, and the full MIT license.

The resulting plugin is self-contained. It includes no hooks, setup scripts, symlinks, MCP servers, or references to unbundled skills.
