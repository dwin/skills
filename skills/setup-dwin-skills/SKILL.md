---
name: setup-dwin-skills
description: Configure this repo for the engineering skills — set up its issue tracker, triage label vocabulary, domain doc layout, and project instruction routing. Run once before first use of the other engineering skills.
disable-model-invocation: true
---

# Set Up Dwin Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker** — where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels** — the strings used for the five canonical triage roles
- **Domain docs** — where `CONTEXT.md` and ADRs live, and the consumer rules for reading them
- **Project instruction routing** — a compact `## Agent skills` block in the repo's host instructions (`AGENTS.md` or `CLAUDE.md`) pointing to `docs/agents/*.md` with concrete workflow cues

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config` — is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root — does either exist? Is either a symlink to the other, or an import/forwarding stub (e.g. `@AGENTS.md`, `@CLAUDE.md`, or a pointer line)? Is there already an `## Agent skills` section (and any repo-specific customizations inside it) in either? Stay within this repo — never inspect or edit global instruction files.
- `CONTEXT.md` and `CONTEXT-MAP.md` at the repo root
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/` — does this skill's prior output already exist, including any user customizations to preserve?
- `.scratch/` — sign that a local-markdown issue tracker convention is already in use
- Installed skills — is `triage` installed (a `triage` skill folder alongside this one, or `triage` in your available skills)? This decides whether Section B runs at all. Is `rollout` installed, and does this repo deploy, apply infrastructure, or change live runtime behavior? This decides whether to include the post-merge rollout cue.
- Monorepo signals — a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. Present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order — one section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's no monorepo, host instructions when one canonical file is already clear).

**Section A — Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it — they need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub** — issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab** — issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown** — issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.) — ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off** — leave it off and don't raise it; a user who wants external PRs in the triage queue can flip the flag in the file later.

**Section B — Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you) — an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no — usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`) — collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C — Domain docs.** Default to **single-context** — one `CONTEXT.md` + `docs/adr/` at the repo root. This fits almost every repo; write it without asking.

Offer **multi-context** — a root `CONTEXT-MAP.md` pointing to per-context `CONTEXT.md` files — only when exploration found monorepo signals. Then confirm which layout they want.

**Host instructions (only if unsettled).** Skip when a single host file exists or a symlink/import already designates one canonical source.

- If neither `AGENTS.md` nor `CLAUDE.md` exists, ask which one to create — don't pick for them.
- If both exist as separate, independent files and neither already has an `## Agent skills` section, recommend one canonical file (the one holding the repo's primary shared instructions, defaulting to `AGENTS.md` when equal) plus a minimal one-line pointer in the other, and confirm.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block (or in-place update preserving any existing user customizations) for the canonical host file, plus any minimal routing pointer proposed for a second independent host file (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed), calling out any preserved customizations on a rerun

Let them edit before writing.

### 4. Write

**Pick and update host instruction files (`AGENTS.md` / `CLAUDE.md`):**

- **Only one exists** — edit that file in place. Never create the other.
- **Both already share guidance** — edit the repo-local target of the symlink, an existing Claude import such as `@AGENTS.md`, or an explicit instruction to read the other file. Preserve the link or forwarding file. If a symlink resolves outside the repo, leave its target alone and use a repo-local location the user selects.
- **Both exist as separate, independent files** — keep one canonical `## Agent skills` block (in the file that already owns it, or the canonical file confirmed with the user) and never duplicate the full block into both. If the secondary file does not already point to the canonical file, add at most a minimal one-line pointer (for example, `See the "Agent skills" section in AGENTS.md for issue tracker, domain docs, and workflow routing.`, or `@AGENTS.md` in a Claude file that already uses imports) once confirmed in step 3. If both files already carry an `## Agent skills` block, offer to consolidate into the canonical file and replace the duplicate with that minimal pointer while preserving unique user lines.
- **Neither exists** — create only the single file the user chose (`AGENTS.md` or `CLAUDE.md`); don't pick for them.
- **Repo scope only** — edit only repo-local files; never edit global host files (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, etc.).

If an `## Agent skills` block already exists in the canonical file, update its managed subsections in place rather than appending a duplicate. Preserve surrounding sections and keep any user-added notes or repo-specific rules inside `## Agent skills`.

The block:

```markdown
## Agent skills

### Issue tracker

[One-line summary of where issues are tracked.] Before filing a ticket, follow `docs/agents/issue-tracker.md` to search for the same problem and reuse the canonical ticket when one already covers the requested outcome.

To split a plan into sequenced tickets, the user can invoke `to-tickets`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout — "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### Post-merge checks

On an authorized request to follow or verify a post-merge deploy, apply, or runtime change, use the `rollout` skill and verify the live target, running revision, and observed behavior.

### Reviews and drafts

- For a named independent reviewer, use `swarm` with the requested model and effort. Report which settings the host confirmed.
- When the user requests an editable draft in a named app, save it as a draft there. Sending or publishing requires its own authorization.
```

Routing rules for this block:

- Reference repo-local `docs/agents/*.md` paths only — never hardcode paths into an installed plugin or global skills directory, and do not copy tracker CLI commands or a full skill catalog into host files.
- Never instruct agents to auto-invoke user-only skills (`to-tickets`, `triage`, `to-spec`, `implement`, etc.). Keep ordinary single-issue requests on `docs/agents/issue-tracker.md`, and distinguish the manual `to-tickets` command for splitting a plan or spec into sequenced tickets.
- Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, omit both.
- Include the `### Post-merge checks` sub-block only when `rollout` is installed and appropriate for this repo (it deploys, applies infrastructure, or changes live runtime behavior). Omit it otherwise.
- Include only the review and draft cues that the project uses. The reviewer cue requires `swarm`. Merge cues with existing instructions for the same workflow.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Then write the docs files using the seed templates in this skill folder as a starting point (on a rerun where the user is not switching trackers or restarting from scratch, preserve existing user edits such as custom tracker notes, a flipped `PRs as a request surface` flag, or custom label overrides):

- [issue-tracker-github.md](./issue-tracker-github.md) — GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md) — GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md) — local-markdown issue tracker
- [triage-labels.md](./triage-labels.md) — label mapping (only if `triage` is installed)
- [domain.md](./domain.md) — domain doc consumer rules + layout

For "other" issue trackers, record the configured project, how to search it for existing work, and how to read and create a ticket using the user's workflow.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` and the `## Agent skills` block directly later — re-running this skill is only necessary if they want to switch issue trackers, refresh routing cues, or restart from scratch.
