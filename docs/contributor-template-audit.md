# Contributor template audit (.github#2)

Snapshot: 24 December 2026, about 12:40-13:00 UTC. Read-only. Covers Rejist, Shakad, Ops Portal,
Customer Portal, Taskerly and Kilppy. Security reporting is out of scope. This repository is
public and the six products are private, so this file names fields and paths and does not copy
product content.

## Which template a contributor gets

GitHub uses a default from a **public** `.github` repository only where a repository has no file
of that type of its own. A valid local `ISSUE_TEMPLATE` folder replaces the whole default folder
([GitHub documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)).

- `.github-private` is private, so its `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md` and
  templates are not organisation defaults.
- This repository supplies one default: the PR template. It has no issue templates,
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` or `SUPPORT.md`.

| Repository | Revision | Local PR template | Local issue templates | Effect |
| --- | --- | --- | --- | --- |
| Rejist | `ee0af800` | yes | six Markdown templates and `config.yml` | local set; blank issues off |
| Shakad | `153cd711` | yes | none found | no default to inherit |
| Ops Portal | `8947e494` | yes | two Markdown templates and four forms, no `config.yml` | local set |
| Customer Portal | `d3f0791f` | yes | none found | no default to inherit |
| Taskerly | `72700689` | yes | none found | no default to inherit |
| Kilppy | `404cdacc` | yes | none found | no default to inherit |
| `.github` | `c56cec96` | yes (the default) | none | |

All trees returned `truncated: false`. All seven PR templates were the same blob, `180cc02b`.
Because every product has its own copy, **editing the copy here changes none of the six**.

Not examined: the chooser and forms as rendered in the product repositories, PRs opened by API or
CLI (which may not use any template), and organisation rules outside these repositories.

## What was sampled

| Sample | Finding |
| --- | --- |
| PR template (blob `180cc02b`) | Asks for `Part of #N` without saying a `Remaining:` line is needed. Lists `not_applicable` without saying the manifest must already allow it. |
| Latest 30 PRs by creation in each of the six products and here | Table below. |
| Latest Guardian "Blocked" review found on a recently updated PR in each of the six products | Lists short reasons. "CI checks are failing" names no check. Every one ends "Push a fix", including when the only reason is that checks are still running. |
| Rejist `bug_report.md`, `feature_request.md`, `improvement.md`, `question.md`, `incident.md`, `config.yml` | The documentation contact link points to the `wiselead-solutions` repository wiki, which is switched off. Several templates ask which product is affected although the issue is already in the Rejist repository. |
| Ops Portal `bug_report.md`, `feature_request.md`, `code-work.yml`, `cloud-work.yml`, `ops-work.yml`, `incident.yml` | The three work forms require a Normal / Low / High / Urgent priority. How that becomes a `priority:p0`-`p3` label is unknown. |

PRs in the sample whose only issue link was `Part of`, and how many of those had no `Remaining:`
line (bodies as they read at the snapshot):

| Repository | `Part of` only | without `Remaining:` |
| --- | --- | --- |
| Rejist | 10 | 7 |
| Shakad | 16 | 15 |
| Ops Portal | 22 | 11 |
| Customer Portal | 20 | 18 |
| Taskerly | 16 | 3 |
| Kilppy | 16 | 14 |
| `.github` | 21 | 21 |

The readiness sweep holds a draft that has `Part of` without `Remaining:`. These counts do not show
why the line was left out, how many PRs were held, or how long anyone waited.

## Changes, in priority order

| Priority | Change | Status | Verification |
| --- | --- | --- | --- |
| 1 | Say in the PR template that `Part of` needs a `Remaining:` line | Applied here | Unfilled template still fails the issue-link check; a synthetic `Part of #1` passes only with a `Remaining:` line |
| 1 | Say when `updated` and `not_applicable` are accepted | Applied here | Matches `documentation-baseline.cjs`; six rows unchanged |
| 2 | Copy the two edits above into the six product templates | Proposal, size S, one PR per repository | Re-compare each file first; do not overwrite local drift |
| 3 | Fix or remove the Rejist documentation contact link | [rejist follow-up](https://github.com/wiselead-solutions/rejist/issues/6263) | Open the link as a signed-in member |
| 4 | Guardian review: name the failing checks, and say "wait" rather than "Push a fix" when checks are only pending | Proposal, size M, needs a decision: it changes bot behaviour in every Guardian | Guardian regression tests with synthetic check lists |
| 5 | Decide how the Ops Portal form priority becomes a label | Decision item | Trace one real triage rule; submit no test issue |

### Before and after

Issue link, before:

```text
<!-- Required issue link: Closes #N, Fixes #N, Resolves #N, or Part of #N -->
```

After:

```text
Required issue link, on its own line. Use `Closes #N` (or Fixes / Resolves) when this PR
finishes the issue. Otherwise use `Part of #N` and add a second line that starts with
"Remaining:" and says what is left on the issue.
```

Documentation impact, added sentence:

```text
Use `updated` only when this PR changes a canonical document for that area, and `not_applicable`
only where `.github/documentation-baseline.json` already marks the area that way.
```

Guardian wording (proposal only): "CI checks have not finished yet. Nothing to push; the Guardian
checks again on its next run."

## No change recommended

- The five headings, six documentation rows and issue-link keywords.
- A shared issue-template folder. Ops Portal and Rejist would ignore it, and nothing sampled shows
  that the other four need one.
- Turning free-text fields into required choices.
- A shared `CONTRIBUTING.md` or `CODE_OF_CONDUCT.md`: a separate decision, with no evidence here
  for or against.

Related work, not repeated here: [.github#55](https://github.com/wiselead-solutions/.github/issues/55)
(README structure), agentic-org#213 and #354 (Guardian findings, closed),
rejist#5733 (template labels, closed) and `.github-private#2`.

This audit does not measure CI timing, contributor drop-off or demand.
