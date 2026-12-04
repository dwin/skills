# Search before create

Before creating a ticket, search the configured tracker for work that already
covers it. Do this for every proposed ticket, including each slice of a
multi-ticket plan. Reusing an existing ticket keeps one place where the work
is discussed, owned, and closed.

This applies to ordinary work tickets. Specs, wayfinder maps, and triage of
incoming issues have their own rules.

## Search

1. Use the tracker and project configured in `docs/agents/issue-tracker.md`.
   If an older configuration omits the search command, use that tracker's
   native search. Search another project when the user or configuration names it.
2. Include open issues and recently closed ones. A ticket closed as done can
   mean the behavior already exists. A ticket closed as not planned, together
   with any match in `.out-of-scope/`, is a prior rejection to surface.
3. Search by the outcome in the user's terms, the domain glossary terms, and
   the key symbols, in several phrasings. A matching ticket rarely uses the
   same title. The issue tracker section of
   [the `why` sources](../../why/references/sources.md#issue-tracker) has the
   search order. Walk up to parent issues, and follow chains of duplicates to
   the canonical ticket. Narrow a query or page through results if a result
   limit cuts off plausible matches.
4. For a multi-slice plan, search once for the whole plan as well as once per
   slice. A parent or epic can already cover the plan.

## Judge each match

Compare problem and outcome, not wording.

- **Same work.** Same problem, same outcome. Reuse it. When several tickets
  match, reuse the canonical one: the one the others are marked duplicates of,
  or else the one holding the decisions and discussion.
- **Partial overlap or a different approach.** The ticket covers part of the
  slice, or proposes a meaningfully different way to reach the same outcome.
  Show it to the user with the choices: reuse it and narrow the new ticket,
  or create the new ticket linked to it. Do not pick silently.
- **Related only.** Same area, different outcome. Create the ticket, and link
  the related one when it helps a reader.

When you cannot tell which case applies, show the candidate with its link and
a one-line reason, and ask.

## When search fails

If search fails, report which lookup failed and why. Continue with independent
slices. Follow any existing direction about filing the affected ticket with
incomplete coverage, or ask whether to proceed. For an empty result, name the
queries that ran.

## Authorization

Searching is read-only. Reusing a ticket does not authorize changing it. Do
not rewrite its title or body, relabel, reassign, reparent, or close it unless
the user authorizes that change.
Adding a sub-issue link or a blocking edge to an existing ticket is a write to
that ticket, so list it in the plan the user approves before you make it.

## Plans that mix new and reused tickets

- Mark each ticket in the proposed breakdown as `new` or `reuse <id>`, with
  the reused ticket's link and state.
- Point blocking edges at the canonical ticket. Retire a blocker only after
  verifying the prerequisite was delivered. A duplicate may point to open
  work, and a closed or rejected ticket can leave the prerequisite outstanding.
- New tickets go under the plan's parent. Do not reparent a reused ticket
  that already has a different parent. Reference it from the new tickets or
  the parent instead, and keep its out-of-scope parts out of the plan.
- Create new tickets blockers first. Record each returned ID or local path as
  it is created. On a retry, read those tickets back and reconcile the remaining
  plan. If a create response was lost, search for that slice before resubmitting.
- Report what was created, reused, linked, and skipped, and any search that
  did not run.
