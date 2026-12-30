# WiseLead GitHub Actions dual-runner policy

## Operating model

WiseLead uses GitHub-hosted and self-hosted runners for different trust and connectivity boundaries.

- Use GitHub-hosted `ubuntu-latest` runners for stateless, read-only, public-Internet jobs.
- Use WiseLead self-hosted runners for deployments, Azure/terraform, Kubernetes, private registries and networks, OIDC workload identity, E2E against private environments, mobile builds, macOS, Windows, Android, and any job that uses repository or organization secrets.
- Do not replace all `runs-on` values globally. Each hosted exception must name the exact workflow and job.

## First rollout

The first approved hosted workload is secret scanning.

```yaml
jobs:
  gitleaks:
    runs-on: ubuntu-latest

  gitleaks-full:
    runs-on: ubuntu-latest
```

A hosted exception is valid only when:

1. The job has no deployment or private-network dependency.
2. The job requires no repository, organization, environment, or private registry secret.
3. The workflow checks out source only and performs read-only or non-privileged analysis.
4. The repository documents the exact workflow/job exception.
5. A repository policy test, where present, allowlists the exact workflow/job pair and rejects other hosted labels.

## Pull request container pool

The `wl-pr` pool runs eligible pull request checks in a fresh container for each job.
Only private repositories selected for the runner group may use it. Jobs that need
Docker, `sudo`, access to the host or a private network, deployment access, OIDC or
repository, organisation or environment secrets are ineligible.

```yaml
runs-on: { group: wl-pr, labels: [wl-pr] }
```

Before a repository is added to the runner group, its `main` branch must have the
`wl-pr` workflow lint. Use this selector after the runner group is configured for the
selected repositories, the host setup is complete and a canary job has verified the
live pool.
See [the runner pool tracking issue](https://github.com/wiselead-solutions/.github/issues/59).

## Rollback

Restore the repository's previous self-hosted runner label for a failed or unauthorised hosted job. Remove manual dispatch support if it was added only for pilot validation.

## Public `.github` repository exception

Owner decision 2026-11-28 ([ai-org#496](https://github.com/wiselead-solutions/ai-org/issues/496), option 1). The public `wiselead-solutions/.github` repository cannot call private reusable workflows and no runner group may serve public repositories (fork pull requests could reach the fleet). Exactly these jobs run on GitHub-hosted `ubuntu-latest`:

- `.github/workflows/pr-guardian.yml`, job `guard`.
- `.github/workflows/auto-sync.yml`, job `auto-sync`.

Both use only the workflow `GITHUB_TOKEN` with the permissions declared in the file. No repository, organization or environment secret exists in this repository, the release-bot App key is not used here, and `pr-guardian.yml` never checks out or executes pull request code. No other job in this repository may use a hosted label. Rollback: restore `runs-on: [self-hosted]` in `pr-guardian.yml` and the org reusable-workflow call in `auto-sync.yml` once a runner group can serve this repository safely.

## Tracking

The rollout is tracked in [wiselead-solutions/.github#43](https://github.com/wiselead-solutions/.github/issues/43).
