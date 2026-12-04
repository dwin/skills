# dwin/skills

Portable skills for disciplined software engineering. The skills are small,
composable Agent Skills that share one installable `dwin-skills` plugin for
Claude Code and Codex. Cursor and other Agent Skills clients can consume the
same `SKILL.md` directories directly.

The separate `sprites` plugin runs builds, tests, data jobs, services, and agent
tasks in Fly.io Sprites. It includes exact-source transfer, persistent cache
guidance, agent coordination, and optional SSHFS editing. Existing Sprite and
GitHub authentication can be reused.

Install it from the same marketplace:

```bash
codex plugin add sprites@dwin
```

In Claude Code, use `/plugin install sprites@dwin`. Add the marketplace as
described below first. Invoke `$sprites:sprites` in Codex or ask an agent to
use Sprites when local resources are constrained. Installing the plugin does
not create a Sprite or start a workload.

## Available skills

User-invoked entry points:

- `grill-with-docs`, `to-spec`, `to-tickets`, and `implement` form the main
  plan-to-delivery flow.
- `triage` turns incoming issues and pull requests into agent-ready work.
- `wayfinder` maps efforts too large or uncertain for a single session.
- `setup-dwin-skills` configures a repository's tracker and domain docs.
- `grill-me` explicitly starts a rigorous decision interview before action.
- `focus-output` keeps session responses action-first and low-distraction.
- `nike-mode` is just-do-it mode. It restates the goal, routes the task to
  the skill or playbook that fits, acts on reversible work without asking,
  and reports only what it verified.
- `autopilot` drives a branch to a reviewed, ready PR, and with `merge`
  merges it.
- `retro` reviews a session for fixes to the agent's environment, and
  `lookback` reviews many sessions for repeated prompts, workflows, and
  corrections, and turns them into changes to skills, instructions, checks,
  or automations.
- `how` explains how a subsystem works from reading its code, and `recall`
  rebuilds what earlier sessions decided and left open on a piece of work.
- `panel` brings three independent reviewers to the same change. Use
  `panel 9.5` to require that score from each reviewer.
- `arena` has several agents attempt one task, then merges the best of their
  attempts into one result.
- `sharpen` rewrites a prompt into a deeper version of the same task before
  it is sent.
- `verifier` writes a project's own skill for proving changes by driving the
  real app, and brings an existing one back in line with the code.
- `eval` measures whether a skill or a model does a set of tasks better, by
  correctness, corrections needed, cost, and time. The starter cases are in
  [`evals/`](evals/README.md).
- `handoff`, `explain`, `to-questionnaire`, and `wait-what` cover session
  transitions, learning, asynchronous discovery, and clarification.

Model-invoked skills:

- `code-review`, `babysit`, and `file-pr` cover review and pull request
  delivery.
- `diagnosing-bugs`, `tdd`, and `prototype` provide evidence-driven ways to
  investigate and build.
- `design`, `domain-modeling`, and `engineering-principles` guide
  design and implementation.
- `refactor` changes the structure of code without changing its behavior,
  and finds what in a codebase is worth refactoring.
- `research` investigates questions against primary sources.
- `why` finds out why code is the way it is from its history and other
  records, and says how sure each answer is.
- `blast-radius` finds what a change can break outside its diff, and proves
  the fact its safety rests on by running real code.
- `figure-it-out` drives a large or unclear task to a checkable finish while
  the user is away, and keeps a work log they can audit.
- `catchup` tells the user what changed since their last message and lays out
  every decision waiting on them.
- `technical-writing` writes docs, PR descriptions, design notes, and messages
  that read right the first time, and `unslop` removes the marks of
  machine-written prose.
- `visual-explainer` compresses multi-option comparisons, request or auth flows,
  blast-radius maps, and rollout plans into interactive visuals on the host's
  native surface (T3 Code, Cursor, Claude, ChatGPT, Codex, and Notion).
- `whats-next` matches a task to the skill, flow, or playbook that fits it.
  Its playbooks cover formal verification, visual parity, and forensics on a
  live process or a captured artifact.
- `rollout` follows a merged change until it is applied, live, and observed.
- `swarm` coordinates work done by other agents: it briefs workers, tracks
  lanes in a ledger, verifies their reports, and adapts to the host's tools
  (T3 Code, Claude Code, Codex, Cursor).
- `managing-workspaces` owns a task's workspace from isolation through storage
  and cleanup, and loads `rift` for Rift commands.
- `rift` installs Rift when needed and isolates tasks in snapshot workspaces.
- `rust-build` configures, diagnoses, and shares Rust compilation caches (sccache, shared target directories, container and CI reuse).
- `wizard` turns manual procedures into resumable shell walkthroughs.
- `interactive-html-input` runs long browser questionnaires with local SQLite
  saving, and verifies HTML answer capture, export fallbacks, and recovery.
- `writing-for-agents` improves durable instructions written for agents.
- `grilling` provides reusable interview discipline for agents and other
  skills.
- `verifying-claims` provides reusable evidence discipline for agents and
  other skills.

The user-invoked entry points above are explicit-only. Claude and Cursor read
that policy from their skill frontmatter; Codex reads the equivalent policy from
`agents/openai.yaml`.

## Autopilot a branch

Invoke `autopilot` to take a branch from local work to a ready PR. Your client
may show the plugin namespace, such as `dwin-skills:autopilot`.

```text
$autopilot
$autopilot merge
```

The workflow keeps the branch current with its base. A reviewer from a
different model family runs `code-review` before anything is pushed. The
implementer fixes, refutes, or defers each finding, then files the PR, marks it
ready, and handles CI and AI-reviewer feedback the same way. `merge` adds a
head-guarded merge once every requirement passes on the current head.

## Install

### Claude Code

Add the marketplace, then install the complete skill collection:

```text
/plugin marketplace add dwin/skills
/plugin install dwin-skills@dwin
```

### Codex

Add the GitHub marketplace, then install the complete skill collection:

```bash
codex plugin marketplace add dwin/skills --ref main
codex plugin add dwin-skills@dwin
```

For local development, replace `dwin/skills --ref main` with the absolute path
to this repository.

### Cursor and other Agent Skills clients

Cursor can import this GitHub repository from **Customize → Rules → Add Rule →
Remote Rule (GitHub)**. It discovers the catalog through `.agents/skills/`,
whose entries point to the canonical packages under `skills/`.

For a manual installation, copy or symlink individual skills into a supported
skills directory such as `~/.agents/skills/`:

```bash
ln -s /absolute/path/to/skills/skills/file-pr ~/.agents/skills/file-pr
```

## Repository layout

```text
.agents/plugins/marketplace.json   # Codex marketplace
.agents/skills/                    # Portable discovery links
.claude-plugin/
├── marketplace.json              # Claude Code marketplace
└── plugin.json                   # Claude Code plugin
.codex-plugin/plugin.json          # Codex plugin
skills/<name>/
├── SKILL.md
├── agents/openai.yaml             # Codex UI metadata
└── references/                    # Optional, loaded on demand
```

Each skill directory is a canonical, independently reusable Agent Skill. The
`dwin-skills` plugin distributes the main collection.
Standalone plugins live under `plugins/<name>/` with their own matching Claude
and Codex manifests. Sprites uses `plugins/sprites/skills/sprites/`; its portable
discovery link lives in `.agents/skills/sprites`.

## Validate changes

```bash
npm ci
npm run check
```

The validator checks every skill against the open Agent Skills specification,
runs Claude Marketplace Lint in strict mode, installs the Codex plugin in an
isolated configuration, and checks Markdown, formatting, JSON, shell scripts,
and GitHub Actions syntax and security. CI runs the same command on every pull
request.

The checks are:

- `claude plugin validate . --strict` for Claude marketplace and plugin schemas;
- `agentskills validate` for portable `SKILL.md` packages, after normalizing
  recognized client-only invocation metadata;
- an isolated `codex plugin add` smoke test for the catalog entry;
- Markdownlint, Prettier, `jq`, ShellCheck, and `bash -n` for repository files;
- actionlint and zizmor for GitHub Actions correctness and security; and
- `npm audit` for the locked Node-based validation toolchain.

Claude and Codex manifests use matching semantic versions. Bump both manifests
when publishing a plugin release.

## Attribution

The initial versions of the imported skills are adapted from
[Matt Pocock's skills collection](https://github.com/mattpocock/skills). The
original `ask-matt` and `setup-matt-pocock-skills` entry points are named
`whats-next` and `setup-dwin-skills` here. See
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for the MIT license notice.

`focus-output` is inspired by Ayoub Ghriss's
[`i-have-adhd`](https://github.com/ayghri/i-have-adhd) skill. The upstream project
is MIT licensed; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for its license text.

The Behavior axis of `code-review` is adapted from the `interrogate` skill in
Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack), and
`swarm`, `rollout`, and several other skills adapt ideas from it.
`blast-radius`, `catchup`, `figure-it-out`, `why`, `unslop`, and
`technical-writing` are adapted from its skills of similar names. `how`,
`recall`, `arena`, and `sharpen` are adapted from its skills of the same
names, `verifier` from its `create-verification-skill` and
`maintain-verification-skill` skills, `lookback` from its `automate-me` skill,
and the worktree audit script in `managing-workspaces` from its
`worktree-audit.sh`. `nike-mode` is adapted from its `poteto-mode` skill,
including the worker rules and its `perf-issue`, `hillclimb`, `shipping`,
`autopilot-full`, and `autopilot-stack` playbooks.
The upstream project is MIT licensed; see
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for its license text.

`unslop` also adapts Siqi Chen's
[humanizer](https://github.com/blader/humanizer) skill, which is based on
Wikipedia's "Signs of AI writing" guide. The upstream project is MIT licensed;
see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for its license text.
