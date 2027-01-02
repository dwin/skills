# Roles

Default model and effort for each role, in order of preference. Resolution
order: an explicit model, provider, or effort the user states in the thread
overrides `~/.config/swarm/local.md`, which overrides this file. For an
unassigned role, use the first available default, or its closest available
model in the same family, and record the choice. If a named reviewer is
unavailable, report it and use a substitute only when authorized. For an
approved private reader, follow the [pre-read check](../SKILL.md#roles).

| Role                         | First choice     | Then              | Effort |
| ---------------------------- | ---------------- | ----------------- | ------ |
| Implementer                  | Claude Opus 5.6  | GPT-6.3 Astra     | high   |
| Exact edits, fully specified | GPT-6.2 Sol      | Claude Sonnet 5.6 | medium |
| Planner, second opinion      | Claude Fable 5.2 | GPT-6.3 Astra     | medium |
| Reviewer                     | see below        | see below         | high   |
| Research and exploration     | GPT-6.2 Sol      | Claude Sonnet 5.6 | medium |
| Prose for people             | Gemini 4 Neon    | Claude Fable 5.2  | high   |
| Bulk analysis                | Claude Haiku 5.5 | GPT-6.1 Terra     | low    |

**Implementer.** Brief it with the goal, constraints, and settled decisions,
and let it plan its own steps. In
[planner-to-executor tests](https://github.com/josemanosalvas/orchestrator-bench),
a plan from a second model did not beat the better model working alone.

**Reviewer.** Pick from a different model family than the implementer: GPT-6.3
Astra for a Claude implementer, Claude Opus 5.6 for a GPT or Gemini implementer. For a
named independent architecture or design reviewer, use the model and effort the
user requested (or fall back to `Planner, second opinion` when no model is
named). Run a docs-only review, and every review round after the first, at
low effort. When no other family is reachable and no privacy condition restricts
the model, use the implementer's family with a fresh context and say the review
was same-family.

**Bulk analysis** is classifying, extracting, or summarizing at volume. Run a
small calibration batch before the full run, and drop a model that stalls or
returns invalid output.

**Prose for people** is PR descriptions, docs, tickets, and messages. Give the
writer the verified facts and evidence, and check its draft against them.

For the most critical correctness work, run two independent reviewers: Claude
Opus 5.6 and GPT-6.3 Astra, both at high effort. Together they
[found more serious bugs](https://github.com/phuryn/experiments/tree/main/build-review-bench/02-ten-code-reviews)
than either one reviewing twice.

## Machine-specific routes

Provider and account names differ by machine. `~/.config/swarm/local.md`,
when present, says which provider instance to prefer for a model on this
machine, and where the ledger for each kind of project lives.
