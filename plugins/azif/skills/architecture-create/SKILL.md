---
name: architecture-create
description: "Use when azif:architecture has resolved a repo to state CREATE, meaning it has no usable architecture document yet."
user-invocable: false
---

# Architecture: Create

Study the repo at `sha` and write its document from scratch, for a developer who has never seen the codebase.

**Precondition:** `azif:architecture` Step 1 ran in this conversation. If not, invoke that skill instead. Its Rules apply here, including those for infrastructure and secrets, and its Step 3 follows this skill.

- Look at live infrastructure only when the repo has deployment evidence (manifests, Terraform, Helm, ArgoCD apps, cloud identifiers) or the user passed `--infra`.
- Set `infra_checked` to today only if at least one live source answered, otherwise to `never`.
- Build the document in `<doc>.draft`, one section at a time. It becomes `doc` only when complete, so an existing document stays usable until then.
- Whatever you only skimmed or could not reach goes under `Unverified`.

## Document format

Non-executable template. Replace every placeholder, keep the section order, and leave out sections that do not apply:

```markdown
---
repo: <id>
branch: <branch>
commit: <full sha>
infra_checked: <YYYY-MM-DD, or never>
entry_pattern: <extended regex; only when there are endpoints or consumers>
---

# <Name>

<What it does, for whom, and its stack, in one paragraph.>

## System context
<Who calls it, what it calls, and where it sits among other systems. Mermaid diagram when there are 3+ parties.>

## Components
<Each main module: path, responsibility, what it depends on. The entry points.>

## Key flows
<The 3-6 paths that explain the system, step by step through named symbols.>

## Interfaces
<Index of every endpoint and consumer, one row each, then jobs and commands.>

| Resource | Entry | Purpose | Handler | Details |
|---|---|---|---|---|
| orders | `POST /orders` | <a few words> | `OrderController.create` | none |

## Data
<Stores, main entities and relations, caches with TTLs, migrations.>

## Configuration
<Variable names, purpose, default, required or not.>

## Deployment and runtime
<How it ships and where it runs: pipeline, environments, resources, scaling.>

## Observability
<Logs, metrics, traces, dashboards, monitors.>

## Development
<Install, run, test, lint: the exact commands.>

## Conventions and pitfalls
<Patterns to follow when adding code. Behavior that would surprise a newcomer, with its cause.>

## Unverified
<What could not be confirmed, and what would confirm it.>
```

Density matters, because future sessions pay to read this. Explain how parts fit and point to the file for detail. Prefer tables for lists. Aim for under 400 lines, not counting the index.

**Index rows:** `Resource` is a short lowercase name, usually the first path segment after any version prefix, or the consumer's domain. Write entries as `METHOD /path/{param}` with the full prefix, `CONSUME <topic>` or `RPC Service.Method`. Contracts and field meanings belong in detail files, which `azif:architecture-api` writes. `Details` is `none`, unless detail files already exist: then use `yes` for entries that have a heading there, and `pending` for entries missing from the index of the document being replaced, if there was one. With `--api`, use `pending` for every entry of the requested resources.

**`entry_pattern`:** the regex that finds route, route-prefix and consumer registrations in this repo, for example `router\.(get|post|put|patch|delete|use)\(|\.subscribe\(`. Updates use it to notice new and removed entries. Run it with `git grep -E` at `sha`, and account for every match in the index. List registrations it cannot see, such as dynamic ones, under `Unverified`.

## Step 1 — Start or continue the draft

If Step 1 of `azif:architecture` printed a `draft` commit that still exists in the repo, continue it: use that commit as `sha` throughout this skill, read the draft, and finish the sections that still say `TODO`. If the commit is gone, start over.

Otherwise create `<doc>.draft` now: the header, then every section heading of the format with the single line `TODO` under it.

Then take a snapshot. Executable. Exports `sha` without touching the checkout, index or hooks:

```sh
root='' sha=''
snap=$(mktemp -d); idx=$(mktemp -u)
GIT_INDEX_FILE="$idx" git -C "$root" read-tree "$sha"
GIT_LFS_SKIP_SMUDGE=1 GIT_INDEX_FILE="$idx" git -C "$root" checkout-index -a --prefix="$snap/"
rm -f "$idx"; echo "snap=$snap"; git -C "$root" ls-tree -r "$sha" | wc -l
```

## Step 2 — Read and write, section by section

Work in the snapshot. For each row, read what it needs, replace that section's `TODO` in the draft, then go on:

| Order | Read | Write |
|---|---|---|
| 1 | README, CLAUDE.md, manifests, directory tree, entry points, wiring | Components |
| 2 | Route and consumer registrations, one resource at a time | `entry_pattern`, Interfaces, adding rows as you go |
| 3 | Models, migrations | Data |
| 4 | Configuration loading | Configuration |
| 5 | The key flows, one at a time, through the real code | Key flows, adding each as you finish it |
| 6 | Dockerfiles, CI, manifests, infrastructure code, logging and metrics setup | Deployment and runtime, Observability |
| 7 | Test setup, and enough tests to see which behavior they pin down | Development, Conventions and pitfalls |
| 8 | Outbound clients, and the draft itself | System context, the opening paragraph |

Treat docs as claims to check against code. Skip vendored, generated and lock files. In a large repo, read every component's entry and public surface, then go deep on the key flows. Add to `Unverified` as you go. Delete the headings of sections that do not apply.

## Step 3 — Look at the infrastructure, if it applies

Collect what code cannot show: environments, scaling, real upstreams and downstreams, monitors. Where live state differs from the code, record both. Add it to the draft after each source you query, then set `infra_checked`.

## Step 4 — Finish

Executable. Publishes the draft when nothing is left to write:

```sh
doc='' snap=''
if grep -nx 'TODO' "$doc.draft"; then echo "UNFINISHED: write the sections above"
else mv "$doc.draft" "$doc" && rm -rf "$snap" && echo "published"; fi
```

If the draft's commit is older than the `sha` in Step 1 of `azif:architecture`, run that step again: it now gives `UPDATE`, which covers the difference. Otherwise return to its Step 3.
