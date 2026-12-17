# GitHub PR artifacts

GitHub pull request artifacts are in public preview. An artifact is a Markdown
or HTML document attached to a PR and shown in its **Artifacts** tab, so
reviewers find evidence in one place instead of scattered across comments.
Each artifact is tied to a commit, the PR head at publish time by default.

Sources:
[Adding artifacts to a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request)
and
[Pull request artifacts](https://docs.github.com/en/pull-requests/reference/pull-request-artifacts).

## Decide whether to publish

Publish an artifact when evidence would help a reviewer and does not fit the
PR description:

- Before-and-after screenshots or a walkthrough video of a UI change.
- A verification or test report, benchmark, or performance analysis.
- An architecture diagram or code tour of how the change fits the system.
- A review summary that points reviewers at where to look.

Skip it for evidence a sentence in the description covers. The description
still carries the problem, outcome, scope, and validation summary on its own;
an artifact adds detail, it does not replace those sections. Link the artifact
from the description's validation section when it holds the proof.

Never put secrets, credentials, customer data, or internal-only hostnames in an
artifact. It is as visible as the PR.

## Check availability

The preview is enabled per account (profile picture, **Feature preview**,
**Pull Request Artifacts**, **Enable**). Publishing needs one of:

- The `gh-pr-artifact` extension for an authenticated `gh`. Check with
  `gh extension list` and install with
  `gh extension install github/gh-pr-artifact`.
- GitHub MCP Server v2.3.0 or later with the `pull_request_artifacts` feature
  on (`--features=pull_request_artifacts` or
  `GITHUB_FEATURES=pull_request_artifacts`). It is off by default, and
  read-only mode exposes only the read tool.
- The REST API, or a workflow (GitHub Actions or an agentic workflow) that
  publishes to the PR it describes.

If none works, put the essential evidence in the PR description or a comment
and report that artifacts were unavailable.

## Publish

Publish after the PR exists and its head is pushed, so the artifact attaches to
the commit the evidence describes.

Markdown report:

```shell
gh pr-artifact publish <pr-url> --name verification-report --body-file report.md
```

Markdown report with screenshots or video. Reference each file in the Markdown
by relative path and pass it with its own `--attach`:

```shell
gh pr-artifact publish <pr-url> \
  --name ui-walkthrough --body-file report.md \
  --attach ./screenshots/before.png \
  --attach ./screenshots/after.png
```

Rendered HTML report, passed as a positional file:

```shell
gh pr-artifact publish <pr-url> report.html
```

Add `--commit <full-sha>` to attach the artifact to a commit other than the
current head, for example evidence captured on an earlier push.

Write report files outside the repository or in an ignored path so they do not
land in the diff.

## Keep artifacts current

Publishing again with the same `--name` updates that artifact instead of adding
another, so use stable names such as `verification-report` or `ui-walkthrough`.
When a later push changes what the evidence shows, republish it against the new
head. Otherwise say in the report which commit it describes.

After publishing, open the PR's **Artifacts** tab and confirm the artifact
renders, its attachments load, and its commit is the one intended.
