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

**Index rows:** `Resource` is a short lowercase name, usually the first path segment after any version prefix, or the consumer's domain. Write entries as `METHOD /path/{param}` with the full prefix, `CONSUME <topic>` or `RPC Service.Method`. Contracts and field meanings belong in detail files, which `azif:architecture-api` writes. `Details` is `none`, unless detail files already exist: then use `yes` for entries that have a heading there, and `pending` for entries missing from the index of the document being replaced, if there was one.

**`entry_pattern`:** the regex that finds route, route-prefix and consumer registrations in this repo, for example `router\.(get|post|put|patch|delete|use)\(|\.subscribe\(`. Updates use it to notice new and removed entries. Run it with `git grep -E` at `sha`, and account for every match in the index. List registrations it cannot see, such as dynamic ones, under `Unverified`.

## Step 1 — Snapshot

Executable. Exports `sha` without touching the checkout, index or hooks:

```sh
root='' sha=''
snap=$(mktemp -d); idx=$(mktemp -u)
GIT_INDEX_FILE="$idx" git -C "$root" read-tree "$sha"
GIT_LFS_SKIP_SMUDGE=1 GIT_INDEX_FILE="$idx" git -C "$root" checkout-index -a --prefix="$snap/"
rm -f "$idx"; echo "snap=$snap"; git -C "$root" ls-tree -r "$sha" | wc -l
```

## Step 2 — Read the code

Work in the snapshot, from the outside in:

1. README, CLAUDE.md, docs, manifests, and the directory tree. Treat docs as claims to check against code.
2. Entry points, then routing and wiring, to find the components.
3. The key flows, followed end to end through the real code.
4. Models, migrations, configuration loading, outbound clients.
5. Dockerfiles, CI, deployment manifests, infrastructure code.
6. Tests, enough to learn how they run and which behavior they pin down.

Skip vendored, generated and lock files. In a large repo, read every component's entry and public surface, then go deep on the key flows.

## Step 3 — Look at the infrastructure, if it applies

Collect what code cannot show: environments, scaling, real upstreams and downstreams, monitors. Where live state differs from the code, record both.

## Step 4 — Write

Write the document to `doc`, delete the snapshot directory, and return to `azif:architecture` Step 3.
