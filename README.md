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
          # Optional BYOK instead of managed credits:
          # openrouter-api-key: ${{ secrets.OPENROUTER_API_KEY }}
          # anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Managed credits use GitHub OIDC (`id-token: write`) and do not need an API key. A managed review deducts a flat workspace credit amount when the action exchanges its OIDC token: `fast` costs 1 credit, `balanced` costs 3 credits, and `deep` costs 12 credits. You can also pass `openrouter-api-key` or `anthropic-api-key` to use your own key with no Semantic credit charge.

## How the sandbox works

- The action starts with `step-security/harden-runner` in block mode with an explicit endpoint allowlist. Egress from the runner is blocked except for GitHub, GHCR, `auth.trysemantic.dev` (the Semantic token endpoint), OpenRouter, and Anthropic when you pass an Anthropic key.
- The review container runs as a non-root user on a read-only root filesystem with all Linux capabilities dropped, `no-new-privileges`, and a read-only workspace mount.
- The review container has no GitHub token and no OIDC token. Only the review inputs, a temporary OpenRouter key, and the repository content are available to it.
- When using managed credits, the host step exchanges the OIDC token with `auth.trysemantic.dev` for a short-lived, capped OpenRouter key and revokes it after the review exits. The review container never receives OIDC tokens or network access to Semantic.
- The check-run publisher runs in a separate step using the same image with the GitHub token, no workspace mount, and a read-only root filesystem. It publishes the check run and adds or updates the `Review with Semantic` link at the bottom of the PR description.
- Encrypted review artifacts are uploaded with `actions/upload-artifact`.

Set `tier` to `fast`, `balanced`, or `deep`. Other inputs are `fail-on`, `retention-days`, `app-origin`, `auth-origin` (default `https://auth.trysemantic.dev`; set empty to use `app-origin`, or to your dedicated auth endpoint when self-hosting), `image`, `github-token`, and the optional API key inputs.
