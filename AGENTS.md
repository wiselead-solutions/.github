# .github — Agent Instructions

The organisation-wide defaults repository for `wiselead-solutions`: the default PR template
(`.github/pull_request_template.md`), the org profile (`profile/README.md`), the staff hub
`README.md`, and a copy of the org ways of working (`docs/WAYS-OF-WORKING.md`). It ships no code
and deploys nothing. Its only workflow is `pr-guardian.yml`; there is
no PR CI.

## Code Review Rules

PRs are reviewed automatically by Claude (the ai-org review loop; Copilot review was retired 2026-10-04 and ChatGPT Codex review 2026-10-27). Keep P0/P1 for defects that would hurt, and say nothing rather than
guess.

**Consequential here — flag at P0/P1:**

- **The default PR template.** Renaming, removing or adding one of the five headings
  (`Executive Summary`, `Technical Summary`, `Testing`, `Risk & Rollout`, `Reviewer Guidance`).
  Repos without their own template inherit this one, and every PR guardian matches those
  headings by text (owner rule, 2026-09-14).
- **Disclosure.** Credentials, internal hostnames, customer names or unreleased plans in
  `profile/README.md` (the org profile page) or the staff hub `README.md`; any mention of an
  Enterprise tier (it does not exist).
- **The guardian.** A weakened `pr-guardian.yml` merge gate (sections, issue link, assignee,
  draft), a widened `permissions:` block, or a merge path that skips its checks.
- **Ways of working.** A `docs/WAYS-OF-WORKING.md` change that contradicts the org rules it
  records (trunk on `main`, PRs draft until merge-ready, PD human-gated) without saying it is
  an owner decision.

**Safe paths — P2 at most:** `docs/ux-psychology-principles.md`, wording and link fixes,
comment-only changes.

**Don't duplicate CI.** There is no PR CI here; the guardian checks the PR body, assignee and
draft state. Don't comment on formatting, Markdown style or naming.

## Documentation baseline enforcement

Before implementation, read [the documentation baseline](docs/documentation-baseline.md)
and `.github/documentation-baseline.json`. Complete every pending area through the linked
adoption issue; reuse canonical documents, record honest coverage and justified exclusions.
Implementation PRs need all six documentation-impact rows under Technical Summary.
Keep the five standard PR headings. The guardian blocks missing/pending/unreadable evidence;
documentation-only completion can proceed. Do not certify unrelated README content as a spec.
Run `node .github/scripts/documentation-baseline.test.cjs` when changing this gate and keep
the trusted validator embedded in the guardian byte-for-byte aligned with its script copy.

## Shared PR and Guardian process

The owner-requested [PR and Guardian standard](docs/pr-guardian-standard.md) is authoritative
for PR metadata and automatic merging. It supersedes older descriptions of guardian matching,
zero-check handling, `develop` routing, and per-sweep merge counts in this file.
Branch from `main`, use the five standard PR headings, set an assignee, link the issue, and keep
the PR draft until merge-ready. Complete the repository's documentation-impact evidence.
Run `node .github/scripts/documentation-baseline.test.cjs` for Guardian changes and the applicable
product checks for product changes. The Guardian merges after a fresh audit; preserve explicit
holds and production approval gates. Its workflow declares the supported repository adapters.

## Local Graphify navigation

See [the scoped runbook](docs/graphify-navigation.md). The project-scoped Codex
skill is `.codex/skills/graphify/` (`$graphify`). For structural code questions,
consult a current local graph with `graphify query`, `explain` or `path`. Verify
important claims in source and use normal `rg`/reads when coverage is insufficient.

Build with `python scripts/graphify-navigation.py`; check with
`python scripts/graphify-navigation.py check`. The configured scope is `.github/scripts`.
These limits override the bundled skill's broader defaults: pinned Graphify
0.9.102, code-only extraction, `GRAPHIFY_BACKEND=none`, no semantic extraction,
hooks or background services. Keep `graphify-out/` ignored. The graph can miss
DI, reflection, property getters, UI markup and runtime routing; it cannot prove
authorization, tenant isolation or deployment safety. Refresh after source changes.

## Model selection

Owner policy (2026-11-26): use balanced and lightweight models for most work.

- Start ordinary coding, debugging, writing, planning and review on an available balanced model at Medium effort: GPT-6.1 Terra / GPT-5.6 Terra or Claude Sonnet.
- Use an available lightweight model (GPT Luna, mini/nano or Claude Haiku) for bounded classification, extraction, summaries, formatting and mechanical work with clear verification. Ambiguous or consequential work starts balanced.
- Treat these names as owner routing preferences, not guaranteed model IDs or benchmark equivalence. Resolve supported IDs from the host; choose an available model in the same class and report substitutions. If model or effort selection is unavailable, state the limitation; never claim a switch occurred.
- Before escalating, inspect relevant context, narrow the task and check the result. Escalate for a concrete capability gap, unresolved complexity or repeated failed attempts; record why. Heavy reasoning (Sol / Fable) and flagship (Astra / Opus) are exceptions, not default architects or reviewers. Return to balanced/lightweight once the difficult slice is resolved.
- Use Medium effort for balanced work and a supported low/default effort for lightweight work; raise effort only when justified. Explicit owner model choices take precedence.
- The master session owns scripts, design decisions, risk calls, final verification and authorized outward-facing actions. Delegates get bounded work, fresh context and the smallest suitable model; they report back. A role title does not require a premium model.
- Skills and agent templates inherit this policy. Do not hard-code premium models or maximum effort without a task-specific reason. Preserve provider restrictions, compiler/schema limits, test requirements, independent review, holds and approval gates; a model change grants no authority.
