# WebSurgeon Audit Action

Run fast, **zero-dependency** AI-readiness (GEO), Technical SEO, and HTTP Security Header audits on every Pull Request — straight from GitHub Actions, with direct auto-fix links to [websurgeon.tech](https://websurgeon.tech).

- **Zero Dependencies** — Runs cleanly via `websurgeon-audit@1.0.2`
- **No Account Required** — Zero-friction CI/CD onboarding
- **CI-Ready** — Supports `--fail-on-critical`, `--json`, and automated PR comments

## Quick Start

Add this to `.github/workflows/websurgeon-audit.yml`:

```yaml
name: WebSurgeon Audit

on:
  pull_request:
    branches: [main]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - name: Run WebSurgeon Audit
        uses: websurgeon/audit-action@v1
        with:
          url: "https://your-staging-url.com"
          currency: "USD"
          fail-on-critical: "true"
```

## Inputs

| Input | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `url` | Yes | — | Target URL (staging, preview, or production) to audit |
| `currency` | No | `'USD'` | Currency for Revenue-at-Risk (`INR` or `USD`) |
| `fail-on-critical` | No | `'true'` | Exit with non-zero code if critical issues are detected |

## Outputs

- `report-url`: Direct link to the WebSurgeon Auto-Fix report (`https://websurgeon.tech/audit?...`).

## License

MIT — Built by [Nikisha Technologies](https://websurgeon.tech)
