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

Every round starts with a fresh reviewer that has no context and none of
your conclusions. Run round 1 on a code diff at the route's default effort or
higher. Run a docs-only diff, and every round after the first, at low effort.
Give it:

- the absolute workspace path, and an instruction to make no edits, commits,
  or GitHub posts;
- the pinned base, the head SHA, and the diff command:
  `git diff <base>...<head>` in round 1, and the delta under
  [Later rounds](#later-rounds) after it;
- the task brief or spec (including any production data or invariant evidence
  it cites), and the repository's standards files;
- an instruction to run `code-review` if the skill is available to it,
  otherwise to review Standards, Spec, and Behavior itself, reporting a
  Behavior finding only when a command it ran shows the failure;
- the reporting bar and severity tiers from `code-review`'s step 4, pasted
  in full;
- the output format: a list of findings, each with severity, `file:line`, the
  failure it causes with its trigger and real-world production likelihood (or,
  for a standards breach, the rule it breaks), the smallest fix, and for a
  Behavior finding the command and its output.

Keep the brief to those facts. In round 1, leave out where you suspect
problems and your own conclusions, because a reviewer told what to expect
tends to confirm it.

Run the reviewer in the foreground, or wait for its completion notification.
A review counts only when its report arrives and names the head SHA it
reviewed.

## Later rounds

From round 2 on, the reviewer reviews the **delta**:
`git diff <prev-head>..<head>`, where `<prev-head>` is the head the previous
round reviewed. It reads every touched file in full at the head and traces the
change's effect on unchanged code. Its brief also carries the previous
findings: the fixes to verify, and each refuted or deferred finding with its
evidence, to reopen only with new evidence (accept refutations backed by code
invariants or production evidence showing effectively zero production
likelihood rather than inventing chained-fault variants). A regression the delta causes takes the normal dispositions wherever it surfaces. A new finding on previously reviewed text whose behavior the delta leaves unchanged counts only at Blocking, when it falls in an **Ask**
class or comes with a reproduced failure. Record any other as a Defer. Review
the whole diff again instead when `<prev-head>` is not an ancestor of the
head, the base branch or merge base changed, or a fix reworked the design.
Round 3 verifies: it checks that the fixes landed and the delta broke nothing,
without a fresh hunt through reviewed text.

A round is clean when every finding from its report has a disposition, every Fix is made, and every Ask is
answered and its answer applied.
