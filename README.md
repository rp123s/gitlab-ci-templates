# CI/CD Pipeline Template Library

Reusable GitLab CI/CD templates that give any repository a complete pipeline — testing, versioning, container builds, Kubernetes deployment, and notifications — by adding a single `include` statement.

## How It Works

```
Your repo (.gitlab-ci.yml)
  └── includes ci/includes.yml
        └── pulls from this template library (version-pinned)
              ├── common.yaml ─── rule anchors for pipeline isolation
              ├── sast.yaml ──── Semgrep security scanning
              ├── semantic-release.yaml ── automated versioning
              ├── kaniko-build.yaml ────── container image build
              ├── helm-deploy.yaml ─────── Kubernetes deployment
              └── notify.yaml ──────────── Slack notifications
```

## Quick Start

**1. Copy `examples/ci/` into your repo:**

```bash
cp -r examples/ci/ your-repo/ci/
```

**2. Pick a unit-test template** (rename to `ci/unit-test.yml`):
- `unit-test-nodejs.yml` for Node.js projects
- `unit-test-python.yml` for Python projects
- `unit-test-placeholder.yml` if you don't have tests yet

**3. Create your `.gitlab-ci.yml`:**

```yaml
include:
  - local: 'ci/includes.yml'

variables:
  APPLICATION_NAME: my-app

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      variables: { RUNNER_TAG: my-org-nonprod, environment: nonprod }
    - if: $CI_COMMIT_TAG
      variables: { RUNNER_TAG: my-org-prod, KUBE_NAMESPACE: my-app, KUBE_CONTEXT: my-org/agents/prod, environment: production }
    - if: $CI_COMMIT_BRANCH
      variables: { RUNNER_TAG: my-org-nonprod, environment: nonprod }
```

Done. Your repo now has the full pipeline.

## Pipeline Flow

```
MR opened ──→ unit-test + SAST ──→ merge
                                      │
push to main ──→ semantic-release ──→ creates tag
                                          │
tag created ──→ kaniko-build ──→ helm-deploy ──→ notify (Slack)
```

Manual web triggers with a `CLUSTER` variable kick off build + deploy on demand.

## Templates

| File | What it does |
|------|-------------|
| `common.yaml` | Rule anchors (`.test-rules`, `.deploy-rules`, `.release-rules`) for pipeline isolation |
| `sast.yaml` | Semgrep static analysis on MRs |
| `semantic-release.yaml` | Conventional commits → SemVer tags, exports `version.env` |
| `kaniko-build.yaml` | Builds container image, pushes to GitLab registry |
| `helm-deploy.yaml` | `helm upgrade --install` with rollout wait |
| `notify.yaml` | Slack webhook notification on deploy |

## Design Principles

- **DAG execution** — jobs use `needs` for maximum parallelism, no stage-blocking
- **Pipeline isolation** — rule anchors ensure test jobs don't run on tag pipelines and deploy jobs don't run on MRs
- **Least-privilege tokens** — `CI_JOB_TOKEN` for most jobs; `GITLAB_TOKEN` scoped to the semantic-release job only
- **Zero config in templates** — all app-specific values come from consumer workflow rules
- **Fail-fast deploys** — `--wait` flag ensures broken deploys surface immediately
- **Non-blocking notifications** — `allow_failure: true` so Slack issues never break a deploy

## Repository Structure

```
pipeline/
├── templates/           # Shared CI/CD job templates
├── examples/            # Consumer reference configs
│   ├── ci/              # includes.yml + unit-test templates
│   ├── nodejs-consumer.gitlab-ci.yml
│   └── python-consumer.gitlab-ci.yml
├── docs/                # Architecture diagrams (Mermaid)
├── .gitlab-ci.yml       # CI for this repo (yamllint + semantic-release)
└── .releaserc.json      # semantic-release config
```

## Contributing

Uses [Conventional Commits](https://www.conventionalcommits.org/) for automated versioning:

```
feat(kaniko): add multi-platform build support   → minor bump
fix(deploy): correct namespace creation          → patch bump
feat!: redesign rule anchors                     → major bump
```

When a new tag is published here, consumers update the `ref` in their `ci/includes.yml` to adopt changes.
