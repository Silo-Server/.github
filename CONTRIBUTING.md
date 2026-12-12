# Contributing to Silo

Contributions are welcome from any workflow, including AI-assisted ones. Most of
Silo was written with AI assistance. Whoever submits the work is responsible for
understanding it, testing it, and explaining it; that applies to maintainers and
external contributors alike.

## Before you start

> [!IMPORTANT]
> Follow the owning repository’s issue rules when it has its own policy.
> Otherwise, open an issue before features, API or behavior changes, schema
> changes, large refactors, or anything else that changes product scope.
> Documentation, typo fixes, and narrow bug fixes in a code repository can go
> straight to a pull request. Changes to the docs on siloserver.org always go
> through an issue, never a pull request; see
> [Docs on siloserver.org](#docs-on-siloserverorg).

Silo is pre-1.0 and moves quickly. Coordinating first avoids duplicate work,
conflicts with changes already in flight, and proposals outside scope. Start in
the repository that owns the behavior:

- [`silo-server`](https://github.com/Silo-Server/silo-server) for the backend,
  web app, native API, Jellyfin compatibility, and plugin host.
- [`silo-apple`](https://github.com/Silo-Server/silo-apple) or
  [`silo-android`](https://github.com/Silo-Server/silo-android) for a client-only
  change.
- [`silo-plugin-sdk`](https://github.com/Silo-Server/silo-plugin-sdk) for plugin
  contracts, or the individual plugin repository for provider behavior.

Cross-repository behavior changes should identify every affected repository
before implementation begins.

## Reporting a problem

Use the issue tracker for the repository that owns the problem. Describe what
you observed before any root-cause theory, and paste raw logs rather than a
summary. Redact credentials, tokens, personal data, and private media details,
mark each redaction, and leave the rest untouched.

## Docs on siloserver.org

To report docs on [siloserver.org](https://siloserver.org/docs) that are wrong,
missing, or out of date, open a docs issue in
[`siloserver.org`](https://github.com/Silo-Server/siloserver.org) instead of a
pull request. Select **Suggest a change** at the bottom of the page, which
fills in the page for you, or use the
[Suggest a docs change](https://github.com/Silo-Server/siloserver.org/issues/new?template=docs.yml) form. Contributors don't open pull requests
in that repository; maintainers make the change from the issue.

## Prepare a focused change

1. Follow the repository’s agent instructions. Read the README and local
   contribution sections that apply to the task. Check coordination rules
   before starting work that requires an issue.
2. Read the existing implementation and tests in the area you are changing.
3. Keep one concern per pull request; avoid unrelated cleanup or refactors.
4. Follow existing patterns and add tests for behavior changes where practical.
5. Exercise user-facing behavior in a running application when you can.
6. Review the whole diff for unintended behavior, generated-file drift, local
   paths, credentials, and stray edits.
7. For non-trivial changes, get an independent or adversarial review and
   resolve its findings before submitting.

Tests are evidence, not proof. Think about effects beyond the files you touched,
and be ready to explain the implementation, alternatives, and tradeoffs in
review.

## Validate your change

Run the focused checks while iterating, then the complete validation gate listed
in the repository's local `CONTRIBUTING.md` or CI workflow. Paste the actual
results into the pull request. Do not report a check as passing if it was
skipped, failed, or ran somewhere other than where you say it did.

## AI-assisted contributions

> [!WARNING]
> Disclose AI use in every issue and pull request. Fabricated APIs,
> observations, vulnerabilities, reproduction steps, logs, or test results get
> the contributor blocked. Bug reports must come from a real reproduction with
> raw logs.

Use this organization-wide disclosure block:

```md
## AI Disclosure

- Harness: exact agent harness or application, or "none"
- Tool(s): exact tool name(s), or "none"
- Model(s): exact model identifier(s) reported by each tool, or "n/a"
- Involvement: Fully AI-generated, human verified | AI-assisted | Human-written, AI-reviewed | No AI used
- Adversarial review: scope, method, findings, and resolutions, or "n/a" when this change does not require independent or adversarial review
```

Repository-specific policies may add evidence or validation requirements. "No
AI used" is a valid disclosure; leaving the disclosure out is not.

## Open the pull request

Check the repository’s submission rules for your role. Follow
[validation](#validate-your-change) and [AI disclosure](#ai-assisted-contributions)
regardless of role. An agent opens a pull request only when the developer
requests it directly or through a workflow that includes publication.

For visible changes, show the same state before and after, including video
for motion or timing. Otherwise include the steps, build or commit and a
short result. Follow the repository’s evidence policy and use an authorized
channel. Keep credentials, personal details, private infrastructure and
review media out of commits.

Use a [Conventional Commit](https://www.conventionalcommits.org/) title and fill
in the pull request template. Link the issue or scope item for non-trivial work;
write `Related issue: N/A — narrow fix` only when no prior coordination was
needed. Keep the commit history intentional and the diff limited to the stated
problem.

## Review expectations

Maintainers may ask for a smaller change, a different implementation, decline
work that no longer fits, or take the idea and implement it separately. Opening
a pull request does not guarantee a merge. If scope is uncertain, ask before
building.
