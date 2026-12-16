# Semantic GitHub Action

Semantic reviews pull requests on your GitHub-hosted runner. The network hardening and OIDC authentication live in your repository's workflow, not inside the Action, so a compromised Action release cannot remove or weaken them.

## Quick start

1. Copy `examples/semantic.yml` to `.github/workflows/semantic.yml`.
2. Open a pull request or push to a pull request branch.
3. Wait for the Semantic check run; the review link is also appended to the bottom of the pull request description as `Review with Semantic`.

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

      - name: Authenticate with Semantic (OIDC)
        id: semantic-auth
        shell: bash
        env:
          SEMANTIC_APP_ORIGIN: https://trysemantic.dev
          SEMANTIC_TIER: balanced
        run: |
          set -euo pipefail

          if [[ -z "${ACTIONS_ID_TOKEN_REQUEST_URL:-}" || -z "${ACTIONS_ID_TOKEN_REQUEST_TOKEN:-}" ]]; then
            echo "Semantic reviews require GitHub OIDC permissions: id-token: write." >&2
            exit 1
          fi
          APP_BASE="$(printf '%s' "$SEMANTIC_APP_ORIGIN" | sed 's:/*$::')"
          if [[ -z "$APP_BASE" ]]; then
            echo "SEMANTIC_APP_ORIGIN must be set for Semantic OIDC authentication." >&2
            exit 1
          fi
          OIDC_RESPONSE="$(curl -fsS -H "Authorization: Bearer ${ACTIONS_ID_TOKEN_REQUEST_TOKEN}" --get --data-urlencode "audience=${APP_BASE}" "${ACTIONS_ID_TOKEN_REQUEST_URL}")"
          OIDC_JWT="$(printf '%s' "$OIDC_RESPONSE" | node -e 'let data="";process.stdin.on("data",chunk=>data+=chunk);process.stdin.on("end",()=>{const payload=JSON.parse(data);if(!payload.value)process.exit(1);process.stdout.write(payload.value);});')"
          MINT_BODY="$(node -e 'process.stdout.write(JSON.stringify({tier:process.env.SEMANTIC_TIER||"balanced"}))')"
          MINT_RESPONSE="$(curl -fsS --retry 3 --retry-delay 2 -X POST "${APP_BASE}/api/v1/action/token" -H "Authorization: Bearer ${OIDC_JWT}" -H "Content-Type: application/json" --data "$MINT_BODY")"
          OPENROUTER_KEY="$(printf '%s' "$MINT_RESPONSE" | node -e 'let data="";process.stdin.on("data",chunk=>data+=chunk);process.stdin.on("end",()=>{const payload=JSON.parse(data);if(!payload.key)process.exit(1);process.stdout.write(payload.key);});')"
          if [[ -z "$OPENROUTER_KEY" ]]; then
            echo "Could not mint a Semantic OpenRouter key for ${GITHUB_REPOSITORY:-this repository}" >&2
            exit 1
          fi
          echo "::add-mask::${OPENROUTER_KEY}"
          unset OIDC_RESPONSE OIDC_JWT MINT_BODY MINT_RESPONSE
          echo "openrouter-api-key=${OPENROUTER_KEY}" >> "$GITHUB_OUTPUT"

      - name: Harden Runner
        uses: step-security/harden-runner@a0aec960f8e7f7f2a0335a089fb53d28a4bedeab # v2.24.0
        with:
          egress-policy: block
          disable-sudo: true
          allowed-endpoints: >
            github.com:443
            api.github.com:443
            ghcr.io:443
            pkg-containers.githubusercontent.com:443
            results-receiver.actions.githubusercontent.com:443
            openrouter.ai:443

      - uses: TrySemantic/action@v1
        with:
          tier: balanced
          app-origin: https://trysemantic.dev
          openrouter-api-key: ${{ steps.semantic-auth.outputs.openrouter-api-key }}
```

Every review authenticates with GitHub OIDC (`id-token: write`) and exchanges the token for a capped OpenRouter run key that expires after 1 hour. A review deducts a flat workspace credit amount when the workflow authenticates: `fast` costs 1 credit, `balanced` costs 3 credits, and `deep` costs 12 credits. Update both `SEMANTIC_TIER` and the `tier` input if you change tiers.

Anthropic BYOK is configured for the organization in the Semantic control panel under organization settings, not in repository workflow files. When an organization has an Anthropic key connected, the control plane registers it during each run's OIDC exchange as a workspace-scoped OpenRouter BYOK credential restricted to that run key, so all model traffic still runs through OpenRouter and flat Semantic credits are still charged. OpenRouter applies its standard BYOK platform fee (5% of model list cost) to BYOK traffic.

## How the controls work

The workflow gives your repository control of the security boundary:

- The `Authenticate with Semantic (OIDC)` step is plain shell in your workflow. It exchanges the GitHub OIDC token with `trysemantic.dev` for a capped OpenRouter key that expires after 1 hour, and passes only that key to the Action step. If the organization has an Anthropic BYOK key connected in the Semantic control panel, the control plane attaches it as a scoped OpenRouter BYOK credential during that exchange. No provider key or revoke step is required in the workflow.
- `step-security/harden-runner` runs as its own workflow step after authentication. It enables block mode with `disable-sudo` before the Semantic Action runs. Egress is blocked except for GitHub, GHCR, GitHub artifact upload, and OpenRouter. `trysemantic.dev`, the GitHub OIDC endpoint, and every other destination are not on the allowlist.
- The `TrySemantic/action` steps only run review, artifact upload, and check-run publishing. The review container runs as a non-root user on a read-only root filesystem with all Linux capabilities dropped, `no-new-privileges`, and a read-only workspace mount. It has no GitHub token and no OIDC token.
- The check-run publisher runs in a separate step using the same Action image with the GitHub token, no workspace mount, and a read-only root filesystem. It publishes the check run and adds or updates the `Review with Semantic` link at the bottom of the PR description.
- Encrypted review artifacts are uploaded with `actions/upload-artifact`.

Because the authentication script and harden-runner step belong to your workflow, a hacked `TrySemantic/action` repository or a new release that removed internal guardrails cannot remove them. The Action also receives no OIDC token and no access to `trysemantic.dev` while under the harden-runner block policy.

The remaining access is the access a review needs: the review step can read the checked-out repository and send review requests to `openrouter.ai` with the short-lived capped key, and the publisher step can update checks and the PR description in this repository using its repository-scoped token. It cannot reach arbitrary hosts, mint additional keys, or push repository contents because the workflow grants `contents: read`.

For stronger supply-chain control, pin `actions/checkout`, `step-security/harden-runner`, and `TrySemantic/action` to full commit SHAs you have reviewed instead of tags. Even if you follow a moving tag, the hardening and OIDC steps stay pinned in your own workflow.

Set `tier` to `fast`, `balanced`, or `deep`. The Action inputs are `openrouter-api-key` (provided by the OIDC step), `tier`, `fail-on`, `retention-days`, `app-origin`, `image`, and `github-token`.
