# Semantic GitHub Action

Semantic reviews pull requests on your GitHub-hosted runner inside a hardened, read-only sandbox.

## Quick start

1. Copy `examples/semantic.yml` to `.github/workflows/semantic.yml`.
2. Open a pull request or push to a pull request branch.
3. Wait for the Semantic check run; the review link is also appended to the bottom of the pull request description as `Review with Semantic`.

The recommended workflow runs on `pull_request` for `opened`, `synchronize`, and `reopened`, covering new pull requests and later commits on pull request branches.

```yaml
name: Semantic

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  checks: write
  pull-requests: write
  id-token: write

concurrency:
  group: semantic-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false

      - uses: TrySemantic/action@v1
        with:
          tier: balanced
          app-origin: https://trysemantic.dev
```

Every review authenticates with GitHub OIDC (`id-token: write`) and exchanges the token for a capped OpenRouter run key that expires after 1 hour. A review deducts a flat workspace credit amount when the action authenticates: `fast` costs 1 credit, `balanced` costs 3 credits, and `deep` costs 12 credits.

Anthropic BYOK is configured for the organization in the Semantic control panel under organization settings, not in repository workflow files. When an organization has an Anthropic key connected, the control plane registers it during each run's OIDC exchange as a workspace-scoped OpenRouter BYOK credential restricted to that run key, so all model traffic still runs through OpenRouter and flat Semantic credits are still charged. OpenRouter applies its standard BYOK platform fee (5% of model list cost) to BYOK traffic.

## How the sandbox works

- The `Authenticate with Semantic (OIDC)` step runs first as a trusted host step. It exchanges the GitHub OIDC token with `trysemantic.dev` for a capped OpenRouter key that expires automatically after 1 hour, and passes only that OpenRouter key to the review step. If the organization has an Anthropic BYOK key connected in the Semantic control panel, the control plane attaches it as a scoped OpenRouter BYOK credential during that exchange. No provider key or revoke step is required in the workflow.
- `step-security/harden-runner` then enables block mode before the review and publish steps. Egress from the runner is blocked except for GitHub, GHCR, and OpenRouter, and `trysemantic.dev` is not on the allowlist. The auth step is the only step that talks to the Semantic control plane.
- The review container runs as a non-root user on a read-only root filesystem with all Linux capabilities dropped, `no-new-privileges`, and a read-only workspace mount.
- The review container has no GitHub token and no OIDC token. Only the review inputs, a temporary OpenRouter key, and the repository content are available to it.
- The check-run publisher runs in a separate step using the same image with the GitHub token, no workspace mount, and a read-only root filesystem. It publishes the check run and adds or updates the `Review with Semantic` link at the bottom of the PR description.
- Encrypted review artifacts are uploaded with `actions/upload-artifact`.

Set `tier` to `fast`, `balanced`, or `deep`. Other inputs are `fail-on`, `retention-days`, `app-origin`, `image`, and `github-token`. Configure Anthropic BYOK in the Semantic control panel under organization settings.
