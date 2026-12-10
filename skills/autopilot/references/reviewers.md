# Reviewers

The local reviewer comes from a different model family than the implementer.
Families share training data and blind spots, so a reviewer from another
family catches more of the implementer's mistakes. Families include Claude
(Anthropic), GPT (OpenAI), and Gemini (Google).

## Choose

1. If the user names a reviewer model or effort, use it. If it is
   unavailable, use the next reviewer for that implementer in `swarm`'s
   [roles table](../../swarm/references/roles.md), keep the family rule
   below, and say in the report which model reviewed and why.
2. Identify your own model family.
3. Use the first route that reaches a model from another family. On that
   route, pick the most capable model from that family:
   - the host's delegation tools, which can run child tasks on another
     provider or model, as in T3 Code, Cursor, or Copilot;
   - an installed CLI, used non-interactively with tool approvals limited to
     read-only work, such as `codex exec`, `claude -p`, `cursor-agent -p`,
     `gemini -p`, or `copilot -p`;
   - a model bridge available in the session, such as an MCP tool that calls
     other models.
4. If no other family is reachable, use a fresh-context subagent of your own
   family. The report must say the review was same-family.

Check that the chosen route actually runs the model you asked for. Record the
effective model and family for the report.

## Brief

Every round starts **blind**: a fresh reviewer with no context and none of
your conclusions. Give it:

- the absolute workspace path, and an instruction to make no edits, commits,
  or GitHub posts;
- the pinned base, the head SHA, and the diff command
  (`git diff <base>...<head>`);
- the task brief or spec (including any production data or invariant evidence
  it cites), and the repository's standards files;
- an instruction to run `code-review` if the skill is available to it,
  otherwise to review Standards, Spec, and Behavior itself, reporting a
  Behavior finding only when a command it ran shows the failure;
- the reporting bar: report a correctness or robustness finding only when it
  names a trigger reachable in the current code (the caller, input,
  configuration, or deploy state that reaches the failure, or for
  documentation and instructions a reader or agent following the text), and
  leave out problems that need a caller, input, or change that does not exist
  yet. Before assigning Blocking or Major severity, assess and state the
  finding's real-world production likelihood alongside impact — not merely
  theoretical reachability under artificial fault injection or synthetic data
  states. Reserve Blocking and Major for realistic production failures (likely,
  or plausible with severe impact; treat untrusted or attacker-controlled
  prerequisites as triggered at will). Lower severity to a non-blocking nit, or
  omit the finding, when it requires chained low-probability faults, artificial
  fault injection, or data states or transaction schedules ruled out by
  invariants or production evidence. A missing requirement is reported with the
  workflow that needs it. Mark style, naming, structure, and hardening
  suggestions that remove no reachable failure as non-blocking nits, unless a
  documented repository standard requires them;
- the output format: a list of findings, each with severity, `file:line`, the
  failure it causes with its trigger and real-world production likelihood (or,
  for a standards breach, the rule it breaks), the smallest fix, and for a
  Behavior finding the command and its output.

Keep the brief to those facts. Where you suspect problems, what you fixed
since the last round, and what earlier rounds found all wait for
reconciliation, because a reviewer told what to expect tends to confirm it.

Run the reviewer in the foreground, or wait for its completion notification.
A review counts only when its report arrives and names the head SHA it
reviewed.

## Reconcile

From the second round on, after the blind report arrives, send the same
reviewer the previous round's findings, each with its disposition and, for a
refutation, the evidence. Ask it to mark each one fixed, not fixed, or
contested with new evidence, to accept refutations backed by code invariants or
production evidence showing effectively zero production likelihood rather than
inventing chained-fault variants, and to withdraw any finding in its blind
report that repeats one it now accepts as refuted. When the route cannot continue a
reviewer's session, start a second reviewer and give it the blind report along
with the earlier findings.

A round is clean when every finding from the blind report and the
reconciliation has a disposition, every Fix is made, and every Ask is
answered and its answer applied.
