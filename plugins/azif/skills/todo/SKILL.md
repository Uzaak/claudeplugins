---
name: todo
description: "Use when the user runs /todo, or asks to add, finish, change, remove or see something on their personal to-do list, as in 'put this on my /todo' or 'coloca isso no meu todo'. Not for tracking the steps of the current coding task."
argument-hint: "[task, or done/remove/edit <task>]"
---

# Todo

Maintain the user's personal to-do list in `~/.data/TODO.md`, one task per line.

## Rules

- **Environment:** a POSIX shell. The list is always `~/.data/TODO.md`, whatever the current project.
- **Record the task, do not perform it.** `/todo send Bruno an email` adds a line. It sends nothing.
- Touch only the lines the request is about. Keep the order and wording of all others, and keep finished tasks in the file.
- Change the list only when the user asks. Work finished in the conversation is not a reason to tick a task: offer to instead.
- Never write passwords, tokens or keys into a task. Say where they are kept.
- Write each task in the language the user gave it in. Reply in English.

## Line format

Non-executable template, `⏳` for pending and `✅` for finished:

```markdown
- ⏳ <action> — <context needed to act on it later>
- ✅ <action> — <context>
```

A line has to make sense weeks later, to someone without this conversation. Start with the action, then add who, what, why, the deadline, and full paths, links or ticket numbers, as far as they are known. Turn relative dates into absolute ones ("Friday" becomes `2027-01-08`). Leave out the dash when there is no context. Use only what the user or the conversation supplied.

Example, after a discussion about a failing deploy, "put this on my /todo" becomes:

- ⏳ Raise the memory limit of `orders-api` to 1 GiB — pods are OOM-killed during the nightly import; set in `~/Developer/orders/deploy/values.yaml`

## Step 1 — Read the list

Read `~/.data/TODO.md` first, for every request. If it does not exist, the list is empty.

## Step 2 — Act

| Request | Action |
|---|---|
| A task | Add it |
| "this", "that" | Take the task and its context from the conversation, then add it. If several things could be meant, ask which |
| Several tasks | Add one line for each |
| Finished ("done", "I sent it") | Change `⏳` to `✅` on that line |
| Reopen, edit, remove | Change or delete that line |
| Nothing, or "show" | Show the pending tasks, and the number finished. Show finished ones when asked |

- When a pending line already covers the task, add any new details to it instead of adding a second line.
- When a finish, edit or removal could match more than one line, ask which. When it matches none, say so.

Add with this command. Executable, once the example line is replaced. The quoted `EOF` keeps quotes, `$` and backticks intact:

```sh
f="$HOME/.data/TODO.md"; mkdir -p "$HOME/.data"
if [ -s "$f" ] && [ -n "$(tail -c1 "$f")" ]; then echo >> "$f"; fi
cat >> "$f" <<'EOF'
- ⏳ Send Bruno an email
EOF
```

Make every other change by editing the matching line in place.

## Step 3 — Reply

Quote the line as it stands. If a new task is too vague to act on later, save it as it is, then ask one short question about what is missing most ("What should the email to Bruno be about, and is there a deadline?"). Work the answer into the same line.
