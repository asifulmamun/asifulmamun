# Claude Code entry point

> **Scope:** Claude Code entry point. Keep this file short and load detailed
> frontend architecture only for relevant tasks.

@AGENTS.md

Start with `AGENTS.md` (imported above) for the repository map and shared coding
guidance. For Copilot, see
[`.github/copilot-instructions.md`](.github/copilot-instructions.md).

For frontend work, read [`frontend/AGENTS.md`](frontend/AGENTS.md). Read
[`frontend/ARCHITECTURE.md`](frontend/ARCHITECTURE.md) only for tasks involving
routes, SSG, localization, page data, SEO, sitemap/robots/llms.txt, theme,
deployment, adding a page or locale, or changing shared layout/document
structure, metadata, or common scripts.

When a change materially changes architecture or shared application behavior,
update the relevant architecture and agent guidance in the same change without
waiting for the user to ask. Keep this documentation scoped to what changed;
routine isolated UI edits do not need architecture-document updates.

Claude-specific: use the skills in `.claude/skills/` (start with `project-safety`),
print a commit message with the `commit` skill instead of committing, and keep
`.claude/settings.local.json` out of git.
