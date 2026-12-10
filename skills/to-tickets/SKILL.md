---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, reusing existing tickets the tracker already holds, published to the configured tracker — edges as text in one file per ticket locally, or native blocking links on a real tracker.
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets** — tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you — run `setup-dwin-skills` if not.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests) — vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

Give each ticket its **blocking edges** — the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change — rename a column, retype a shared symbol — whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket — green is promised only there.

### 4. Search for existing tickets

Before proposing any ticket for creation, search the configured tracker for work that already covers it — the whole plan and each slice. Follow [search-before-create](references/search-before-create.md): match on problem and outcome, reuse the canonical ticket for the same work, show partial overlaps and alternative approaches to the user, and report a search that could not run as not searched rather than as no duplicates.

### 5. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **New or reused**: `new`, or `reuse <id>` with the existing ticket's link and state
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work
- **Sprint, points, assignee** (trackers with these fields, such as Jira): a recommendation for each — the active or next sprint from the board, points from similar finished tickets in the same project, and the user when they are doing the work

List any overlapping tickets you could not classify, and any search that did not run.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct — does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?
- Is each reuse right, and should any overlap be reused instead of created?
- Which sprint, points, and assignee should each new ticket get? Accept the recommendation, a different value, or backlog, unestimated, or unassigned. Set none of these fields without the user's answer.

Iterate until the user approves the breakdown.

### 6. Publish the tickets to the configured tracker

Publish the approved tickets with the sprint, points, and assignee the user chose. Create only those marked `new`. Reference reused tickets by ID and make only the updates the user authorized, including blocking links. Use the tracker configured by `setup-dwin-skills`:

- **Local files** → write one file per new ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md` in dependency order. Start at `01` in an empty directory and continue after the highest existing number on later runs. Preserve existing files and IDs. Each file's "Blocked by" lists the numbers/titles it depends on, or the path of a reused ticket file. Use the per-ticket file template below.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per new ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers, including the IDs of reused tickets. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. If the source was an existing issue, make each new ticket its sub-issue (tracker doc's operation); a reused ticket keeps its own parent. Apply the `ready-for-agent` triage label to new tickets unless instructed otherwise — they are agent-grabbable by construction.

Finish by reporting which tickets were created, reused, and linked, with their IDs.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close a parent issue or rewrite its title or body. Adding the tickets as its sub-issues is fine.

```markdown
# <NN> — <Ticket title>

Status: ready-for-agent

Blocked by: <local ticket numbers, a path for a ticket in another feature, or None>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective — not a layer-by-layer implementation list.

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2
```

```markdown
## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective — not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, new or reused, or "None — can start immediately".
```

In either form, avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.
