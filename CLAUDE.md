# Claude Plugins Project

This is a **Claude Plugin** — a Claude Code plugin repository. It contains skills, agents, and related assets that extend Claude Code's behavior.

**IMPORTANT: Everything developed here must stay inside this project's folder. Do not create, modify, or delete any files outside of this directory under any circumstances.**

## Scope Rule

When working on anything in this project, **only touch files within this project folder**. Never modify files outside this directory. This is a hard boundary — no exceptions.

## Structure

- `plugins/uzaak/` — user's own plugin (skills, agents, assets, references)
- `plugins/bmad_v1/` — bmad_v1 plugin (skills, agents, assets, references)
- `plugins/azif/` — personal knowledge kept in `~/.data` at runtime:
  - `/architecture` (entry point) routes to `architecture-create`, `architecture-update` and `architecture-api`; one document per repo in `~/.data/architecture/`, plus optional per-resource API detail files in a directory of the same name. Work is saved as it goes: an unfinished document is `<name>.md.draft`, unwritten API details are `pending` index rows, and a plain `/architecture` resumes both
  - `/todo` maintains the to-do list in `~/.data/TODO.md`, one task per line
- `plugin.sh` — plugin installation/management script
- `docs/superpowers/specs/` and `docs/superpowers/plans/` — design specs and implementation plans (e.g. remote-me v2 transport designs)

## Working on Skills

Skills live in `plugins/<plugin-name>/skills/` as `.md` files. When asked to create, edit, or improve a skill:

1. Work only on the `.md` files inside the `skills/` directories.
2. Follow the skill format established by existing files in the same directory.
3. Do not create files outside this project folder.
4. Use the `superpowers:writing-skills` skill when creating or editing skill files.
5. Never write a dollar sign followed by a digit in a `SKILL.md`, code blocks included: Claude Code replaces it with the skill's arguments. In awk write `$(1)`; in shell functions loop over `"$@"`.
