# Roles

Default model and effort for each role, in order of preference. Resolution
order: an explicit model, provider, or effort the user states in the thread
overrides `~/.config/swarm/local.md`, which overrides this file. For an
unassigned role, use the first available default, or its closest available
model in the same family, and record the choice. If a named reviewer is
unavailable, report it and use a substitute only when authorized. For an
approved private reader, follow the [pre-read check](../SKILL.md#roles).

| Role                     | First choice      | Then          | Effort |
| ------------------------ | ----------------- | ------------- | ------ |
| Implementer              | Claude Opus 5.5   | GPT-6.1 Sol   | high   |
| Planner, second opinion  | Claude Fable 5.2  | GPT-6.1 Sol   | high   |
| Reviewer                 | see below         | see below     | medium |
| Research and exploration | Claude Sonnet 5.5 | GPT-6.1 Terra | medium |
| Bulk analysis            | Claude Haiku 5.5  | GPT-6.1 Terra | low    |

**Reviewer.** Pick from a different model family than the implementer: GPT-6.1
Sol for a Claude implementer, Claude Opus 5.5 for a GPT implementer. For a
named independent architecture or design reviewer, use the model and effort the
user requested (or fall back to `Planner, second opinion` when no model is
named). Run a docs-only review, and every review round after the first, at
low effort. When no other family is reachable and no privacy condition restricts
the model, use the implementer's family with a fresh context and say the review
was same-family.

**Bulk analysis** is classifying, extracting, or summarizing at volume. Run a
small calibration batch before the full run, and drop a model that stalls or
returns invalid output.

Send the most critical correctness work to the implementer's first choice at
its highest effort.

## Machine-specific routes

Provider and account names differ by machine. `~/.config/swarm/local.md`,
when present, says which provider instance to prefer for a model on this
machine, and where the ledger for each kind of project lives.
