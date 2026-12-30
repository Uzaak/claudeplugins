---
name: architecture-update
description: "Use when azif:architecture has resolved a repo to state UPDATE, or to CURRENT with --infra, meaning its architecture document exists and needs refreshing."
user-invocable: false
---

# Architecture: Update

Bring the document from `old` to `sha` by reading what changed, not the whole repo.

**Precondition:** `azif:architecture` Step 1 ran in this conversation. If not, invoke that skill instead. Its Rules apply here, including those for infrastructure and secrets, and its Step 3 follows this skill.

- The diff decides what is true. Commit messages only explain why: a change can be made and reverted within the range.
- Edit the affected passages in place and leave the rest as it is.
- For state `CURRENT`, go straight to Step 4. If `old` equals `sha` otherwise, only details are behind or pending: return to `azif:architecture`.
- Change `commit:` last, so an interrupted run is simply repeated. Edits already made stay valid, because they describe `sha`.
- Keep to the document's section set: System context, Components, Key flows, Interfaces, Data, Configuration, Deployment and runtime, Observability, Development, Conventions and pitfalls, Unverified. Add a missing one only when there is something to put in it.
- Recheck live infrastructure only when the user passed `--infra`, or the diff touches deployment manifests, infrastructure code, or the external services the application uses.
- Set `infra_checked` to today only if a live source answered and you covered Deployment and runtime, Observability and System context. Otherwise leave it.

## Step 1 — Size the change

Read `doc`, then run this. Executable:

```sh
root='' old='' sha='' doc=''
cd "$root"
git log --no-merges --format='%h %s' "$old..$sha" | head -100
git diff --shortstat "$old" "$sha"
echo "files: $(git diff --name-only "$old" "$sha" | wc -l) changed of $(git ls-tree -r --name-only "$sha" | wc -l)"
git diff -M --name-status "$old" "$sha" | head -300
echo "changed lines per directory:"
git diff --numstat "$old" "$sha" | awk '{n=$(3); sub(/\/[^\/]*$/,"/",n); s[n]+=$(1)+$(2)} END{for(k in s) print s[k], k}' | sort -rn | head -40
pattern=$(sed -n 's/^entry_pattern: //p' "$doc" | head -1)
if [ -n "$pattern" ]; then
  t=$(mktemp -d)
  git grep -hE -e "$pattern" "$old" | sed 's/^[[:space:]]*//' | sort > "$t/old"
  git grep -hE -e "$pattern" "$sha" | sed 's/^[[:space:]]*//' | sort > "$t/new"
  echo "registrations: $(wc -l < "$t/new"), changes:"; diff "$t/old" "$t/new" | grep '^[<>]'; rm -rf "$t"
fi
```

If more than half the files changed, or the main structure was replaced, invoke `azif:architecture-create` instead: a rebuild is cheaper and more accurate.

## Step 2 — Read the diff in parts

Command example, run in `root` with `old` and `sha` filled in. Replace `.` with the directories of one part. Add the repo's own generated and vendored paths to the exclusions:

```sh
git diff -M "$old" "$sha" -- . ':(exclude,glob)**/*.lock' ':(exclude,glob)**/package-lock.json' ':(exclude,glob)**/pnpm-lock.yaml' ':(exclude,glob)**/go.sum' ':(exclude,glob)**/vendor/**' ':(exclude,glob)**/*.min.*' ':(exclude,glob)**/*.snap'
```

- Up to about 800 changed lines: read it all at once.
- Above that: read it in parts of up to 800 lines, grouped by directory from the counts in Step 1. Start with entry points, interfaces, models, configuration and deployment. Do Step 3 for each part before reading the next.
- Use `--stat` for tests and repetitive edits.
- A diff shows that code changed, not that it runs. Before documenting new behavior, use `git grep` at `sha` to confirm something reaches it: a caller, a route, a build step.
- When a hunk is unclear alone, read the file with `git show "$sha:<path>"`, or search with `git grep <text> "$sha"`.

## Step 3 — Edit the document

1. For each change, ask whether it makes a sentence false or leaves out something a new developer needs. Most bug fixes do neither.
2. Search the document for every deleted or renamed file, symbol, variable, endpoint and dependency, and correct or delete each mention, diagrams included.
3. Add new facts where they belong in the existing sections.
4. Bring the `Interfaces` index in line with every registration change from Step 1. Under `Details`, give a new entry `pending` when Step 1 of `azif:architecture` printed `details` above 0, otherwise `none`. An endpoint whose method or path changed is a new entry, and the old one is deleted. If the repo has endpoints or consumers but no `entry_pattern`, add both as described in `azif:architecture-create`. If the diff registers entries in a way the pattern misses, widen the pattern.
5. Remove `Unverified` entries that the diff settles.

Example: Redis is swapped for Memcached.

- Right: "Sessions are cached in Memcached (`src/cache.ts`, TTL 15 min)."
- Wrong: "Sessions are now cached in Memcached, which replaced Redis."

## Step 4 — Recheck infrastructure, if it applies

With `--infra`, cover all of Deployment and runtime, Observability and System context. Otherwise check just the resources the diff touches.

## Step 5 — Stamp

Set `branch:` and `commit:` to the new values. When the diff changes nothing the document says, this is the whole edit. Return to `azif:architecture` Step 3.
