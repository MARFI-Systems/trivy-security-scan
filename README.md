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
