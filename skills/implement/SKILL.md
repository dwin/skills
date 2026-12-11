---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and
state its title before starting. If the reference is ambiguous, ask.

Use `tdd` where possible, at pre-agreed seams.

Run focused validation while changing the code and repository-required checks
before delivery. Repeat broader checks when later changes or failures warrant
them.

## Hold the scope

Implement what the spec or tickets ask for. Do not add helper functions,
abstraction layers, configuration options, or defensive scaffolding that no
ticket requested. Do not widen the work into adjacent cleanup, refactoring, or
documentation.

Compare the diff against the requirement and revert anything the work did not
need.

## Keep the ticket current

When the work has a ticket, propose each tracker update as one line and apply
it only after the user confirms: the status transition when work starts, a
comment when a decision or finding changes the plan, and the PR link once one
exists. When the work needs more than the ticket's acceptance criteria,
propose splitting the extra into a new linked ticket and keep this ticket's
scope. Once the work is merged, or deployed when the acceptance criteria
require it, propose closing the ticket with the evidence: PR, merge commit, or
rollout check.

Before any update to a ticket assigned to someone else, including a comment,
ask the user and name the assignee. Leave its status and fields to the
assignee, and with approval post the proposed change as a comment for them.

## Deliver

Once done, use `code-review` to review the work.

For an existing PR, a request to implement fixes or address valid feedback
includes committing and pushing the validated changes to that PR, unless the
user asks to keep them local. Verify the remote head and inspect its checks
after pushing. Permission to fix code does not include review replies, thread
resolution, rebasing, force-pushing, merging, or deployment.

For new work, follow the delivery boundary already agreed with the user. If
publication was not requested, leave validated changes local. Use `file-pr`
when they want a pull request.
