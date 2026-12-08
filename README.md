# trivy-security-scan
Shared reusable GitHub Actions workflow: Trivy dependency, IaC, secret, and container scanning with auto-filed security issues. Called by repos across MARFI-Systems, Offworld-Ventures, and dr-danny.

## Semgrep code scan

`.github/workflows/semgrep-scan.yml` runs Semgrep (`p/default`, version pinned, metrics off) on the calling repo's own code and keeps one auto-updated issue titled "Semgrep Code Findings" (ERROR and WARNING findings; closes itself when clean). Runs on GitHub-hosted `ubuntu-latest`.

Caller (`.github/workflows/semgrep-security.yml`):

```yaml
on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  schedule:
    - cron: '47 13 * * 1'
  workflow_dispatch: {}
permissions:
  contents: read
  issues: write
jobs:
  semgrep:
    uses: MARFI-Systems/trivy-security-scan/.github/workflows/semgrep-scan.yml@<commit-sha>
    permissions:
      contents: read
      issues: write
```

## Secret scan (TruffleHog)

`.github/workflows/secret-scan.yml` runs TruffleHog 3.100.1 (checksum-verified binary) over git history: the PR or push range on PRs/pushes, the full history on schedule/manual runs. Findings go to one issue titled "Secret Scan Findings" (labels `security`, `secret-scan`, assigned to dr-danny) with detector, file, line and commit only, never the secret value. The job fails when a verified live secret is found. Caller job: `uses: <owner>/trivy-security-scan/.github/workflows/secret-scan.yml@<commit-sha>` with `contents: read` and `issues: write`.
