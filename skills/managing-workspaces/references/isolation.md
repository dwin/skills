# Isolation

## Git worktree

The default on a local machine. From the repository's regular checkout, fetch
and branch from the fetched base:

```bash
git fetch origin
git worktree add --no-track -b <task-branch> ~/.t3/worktrees/<repo>/<task> origin/<base>
```

`--no-track` leaves the task branch without an upstream. Branching from
`origin/<base>` otherwise makes the base its upstream, and a later plain
`git push` aims at the base branch. Publish the task branch under its own name
with `git push -u <remote> HEAD`, naming the remote that will hold the PR's
head branch: `origin`, or the fork's remote when `origin` is the upstream.

Worktrees share the repository's objects, refs, and stash stack, so a branch
checked out in one cannot be checked out in another, and a bare `git stash`
lands where every other worktree can pop it. Set work aside with a WIP commit
on the task branch instead.

## Fresh clone

Use a clone when the task needs its own `.git`: the branch is already checked
out in another worktree, or the task changes repository-wide Git config or
hooks. Clone into `~/.t3/worktrees/<repo>/<task>`, branch as above, and install
dependencies with the repository's normal setup.

## Rift

Use Rift when the user asks for it or for a snapshot of a checkout's current
state, including uncommitted changes. Load the `rift` skill for its commands.
A Rift removal moves the workspace to Rift's trash and frees no disk space
until `rift gc`.

### Blockers

Rift snapshots a regular Git checkout. It refuses four kinds of source:

- **A linked worktree.** Create the Rift from the repository's regular
  checkout instead.
- **A checkout with an active Git operation or lock file**, such as a rebase,
  merge, cherry-pick, bisect, or a leftover `index.lock`. That state belongs to
  whoever started it. Leave it in place and use another source.
- **A checkout containing a FIFO.** Secret managers can serve `.env` as a named
  pipe, and the snapshot fails or hangs on it. Find pipes with
  `find <source> -type p -not -path '*/.git/*'`.
- **A checkout whose `.git` holds a socket.** A linked worktree running Git's
  fsmonitor daemon leaves `.git/worktrees/<name>/fsmonitor--daemon.ipc` in the
  regular checkout, and `rift create` fails with
  `unsupported filesystem entry`. The daemon belongs to that worktree's
  session. Leave it running and use another source.

For a requested snapshot, use the specified checkout and record its staged,
unstaged, and untracked changes; keep inherited changes out of task commits.
If that source has a blocker, report it and ask before using a source that
omits the requested state.

### Seeds

When the user asks for a Rift without naming a source, use the repository's
seed: a regular clone kept only as a Rift source, on the default branch, with
no local edits, FIFOs, linked worktrees, or running work. Each repository has
one seed, at `~/.t3/seeds/<repo>`. Reuse it for every Rift, and clone it there
only when it is missing. `git fetch` in the seed before creating the Rift, then
branch inside the Rift from the fetched base:

```bash
git switch --no-track -c <task-branch> origin/<base>
```
