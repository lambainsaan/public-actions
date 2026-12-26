# public-actions

Sanitized, read-only mirror of generic, SHA-pinned GitHub Actions workflows and composite actions.

This repository does not accept direct pull requests or issues. Changes are authored and reviewed upstream and published here automatically after automated secret, PII, and allowlist verification.

## Available Workflows & Actions

- **`.github/workflows/tofu-stack.yml`**: Reusable OpenTofu workflow supporting `pr-check`, `apply`, `drift`, and `lock-ops` modes with:
  - Static gates (`tofu fmt -check`, `tofu validate`, `tflint`, `trivy config`)
  - Shared OpenTofu plugin cache (`actions/cache`)
  - Read-only `plan` vs. read-write `apply` GitHub Environment OIDC isolation
  - Checksum-verified `tflint` and `conftest` downloads
  - Inline OPA/Conftest destructive-change guard on stateful resource types
  - Encrypted `tfplan.bin` handoff verified by Git tree SHA, `state_serial`, and SHA-256
  - Single sticky PR plan summary comment
  - Non-mutating `plan -refresh-only` drift detection
- **`.github/workflows/ci-webhook-notifier.yml`**: Generic JSON webhook notifier for workflow completion events.
- **`.github/actions/discord-alert/action.yml`**: Composite action that posts a status embed to a caller-supplied Discord webhook URL.

## Supply-Chain Pinning

Always pin reusable workflows and actions to an immutable 40-character commit SHA:

```yaml
jobs:
  pr-check:
    uses: lambainsaan/public-actions/.github/workflows/tofu-stack.yml@<40-char-commit-sha>
```
