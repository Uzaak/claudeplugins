---
name: architecture-api
description: "Use when azif:architecture hands over endpoint or consumer details to write or refresh, or a question about which repos call an endpoint or use an event."
user-invocable: false
---

# Architecture: API Details

Keep one detail file per API resource: contracts, field meanings and flows for each endpoint and consumer. The reader is a model, so write compact notation, not prose or diagrams.

**Precondition:** for writing and refreshing, `azif:architecture` Step 1 ran in this conversation and the main document is at `sha`. If not, invoke that skill instead. Its Rules apply here, and its Step 3 follows this skill. For a question about usage, go straight to "Who uses this".

## Rules

- Files live in the document's directory: `doc` without `.md`, then `<resource>.md`, or `_shared.md` for middleware and types used by several resources.
- The heading `## <entry>` equals the index entry exactly. A file may cover only some entries of its resource: the index's `Details` column says which.
- `sources` lists every file that decides the entry's behavior: handler, services, models, types, clients. Updates rely on it to find stale entries.
- Where a schema exists (OpenAPI, protobuf, typed models), point to it with `schema:` and record only what it does not say: meaning, units, who sets the field, hidden rules.
- End a field's meaning with `?` when only its name suggests it. Confirm the others in code.
- Write names other repos would search for in one form: `METHOD /path/{param}`, `CONSUME <topic>`, `RPC Service.Method`, `calls: <repo or service> <entry>`, `emits: <topic>`.
- Set `commit:` in a file last, once all its entries are true at `sha`.

## File format

Non-executable template. Leave out lines that do not apply:

```text
---
commit: <full sha>
---
# <resource>

## POST /orders
handler: OrderController.create | auth: jwt, scope orders:write | idempotent: Idempotency-Key, 24h
sources: src/orders/controller.ts, src/orders/service.ts
uses: ErrorBody, rate-limit
in: CreateOrder
flow:
  1 validate -> fail: 422
  2 OrderService.create -> tx: insert orders, order_items
  3 PaymentClient.charge -> timeout: status=pending | declined: 402
calls: payments-api POST /charges
emits: order.created
out: 201 Order | 402 ErrorBody | 422 ErrorBody

## CONSUME payment.settled
handler: SettlementConsumer.handle | group: orders | ack: after commit | order: per order_id
sources: src/orders/settlement.ts
retry: 5x exponential | dlq: payment.settled.dlq | dedupe: event_id
in: PaymentSettled
flow:
  1 load order -> missing: dlq
  2 set status=paid

### type CreateOrder
schema: openapi.yaml#/components/schemas/CreateOrder
  customer_id  uuid  req  billing customer, not the login user
  total        int   req  cents, tax included; recomputed, 422 on mismatch
```

`uses` names entries of `_shared.md`, which have the same `## <name>` and `sources:` lines.

## Step 1 — Choose the work

- **`--api <resource>` or `all`:** write or fully re-check every entry of those resources, reading the code at `sha`. If the name matches no resource in the index, list the resources and ask.
- **Entries marked `pending` in the index:** write each one from the code at `sha`, in its resource's file. Create the file if there is none. Leave the resource's `none` entries alone.
- **Existing detail files that are behind:** refresh them with Step 2.

## Step 2 — Find stale entries

Executable. Compares each file from its own commit:

```sh
root='' sha='' doc=''
d="${doc%.md}"; t=$(mktemp -d)
find "$d" -name '*.md' | sort > "$t/files"
while IFS= read -r f; do sed -n 's/^sources: //p' "$f"; done < "$t/files" | tr ',' '\n' | sed 's/^ *//; s/ *$//' | sort -u > "$t/claimed"
: > "$t/all"
while IFS= read -r f; do
  old=$(sed -n 's/^commit: //p' "$f" | head -1)
  [ "$old" = "$sha" ] && continue
  echo "== $(basename "$f") old=$old"
  if [ -z "$old" ] || ! git -C "$root" cat-file -e "$old^{commit}" 2>/dev/null; then echo "RECHECK ALL"; continue; fi
  git -C "$root" diff --no-renames --name-only "$old" "$sha" > "$t/changed"; cat "$t/changed" >> "$t/all"
  awk -v list="$t/changed" 'BEGIN{while((getline l < list)>0)c[l]=1}
    /^## /{e=substr($(0),4)}
    /^sources: /{s=substr($(0),10); n=split(s,a,/ *, */); for(i=1;i<=n;i++) if(a[i] in c) print "touched: " e " <- " a[i]}' "$f"
done < "$t/files"
sort -u "$t/all" | grep -vxFf "$t/claimed" | grep -vE '\.(md|lock|snap)$|(^|/)(vendor|node_modules|tests?|__tests__)/|lock\.(json|yaml)$|go\.sum$|_test\.|\.(test|spec)\.' | sed 's/^/unclaimed: /'
rm -rf "$t"
```

- **`touched`:** read the diff of that source from the file's `old`, and correct the entry. When a `_shared.md` entry changes, check each entry that `uses` it.
- **`unclaimed`:** settle every one. Find what depends on it (`git grep` its changed functions at `sha`), then correct the affected entries and add the file to their `sources`, or rule it out. A dependency upgrade or a global configuration change belongs here too.
- **`RECHECK ALL`:** re-check the whole file against the code.
- **Index changes:** delete entries that left the index. Delete a file that has no entries left.

## Step 3 — Stamp

Set `commit:` in every file handled, including those with nothing to correct. Set the index's `Details` column to `yes` for every entry that has a heading, and `none` for the rest.

## Step 4 — Check

Executable. It prints nothing when the files, their sources and the index agree:

```sh
root='' sha='' doc=''
d="${doc%.md}"
grep -E '\| *pending *\| *$' "$doc"
find "$d" -name '*.md' | sort | while IFS= read -r f; do n=$(basename "$f" .md)
  grep -qx "commit: $sha" "$f" || echo "STALE DETAILS: $n"
  awk -v n="$n" 'function chk(){if(e!=""&&!ok)print "no sources: " n ": " e} /^##+ /{chk(); e=""; ok=0} /^## /{e=substr($(0),4)} /^sources: /{ok=1} END{chk()}' "$f"
  sed -n 's/^sources: //p' "$f" | tr ',' '\n' | sed 's/^ *//; s/ *$//' | sort -u | while IFS= read -r p; do git -C "$root" cat-file -e "$sha:$p" 2>/dev/null || echo "missing source: $n: $p"; done
  grep -niE 'previously|formerly|no longer|used to be|was (replaced|removed|renamed)|now uses' "$f"
  [ "$n" = _shared ] || sed -n 's/^## //p' "$f" | while IFS= read -r e; do grep -E "^\| *$n *\|" "$doc" | grep -qF "\`$e\`" || echo "not in index: $n: $e"; done
done
awk -F' *[|] *' '$(6)=="yes"{gsub(/`/,"",$(3)); print $(2) "\t" $(3)}' "$doc" | while IFS="$(printf '\t')" read -r n e; do
  grep -qxF "## $e" "$d/$n.md" 2>/dev/null || echo "no details for: $n: $e"; done
```

Fix everything it prints, then return to `azif:architecture` Step 3.

## Who uses this

Search all documents. Executable, with the entry or topic filled in:

```sh
q='POST /charges'; cd "$HOME/.data/architecture" || exit 0
grep -rnF --include='*.md' -- "$q" .
echo "entries without details, per resource:"; grep -rE --include='*.md' '\| *(none|pending) *\| *$' . | awk -F'|' '{split($(1),p,":"); print p[1] $(2)}' | sort | uniq -c
```

Answer with the matches, then name the repos and resources without details, and say that repos with no document were not searched. No match there does not mean no use.
