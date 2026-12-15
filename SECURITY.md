# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly:

1. **Do NOT open a public issue.**
2. Email [zgaoua72@gmail.com](mailto:zgaoua72@gmail.com) with details.
3. Allow up to 48 hours for an initial response.

We take all security reports seriously and will work to address them promptly.

## Supply Chain Security

This project implements multiple layers of supply chain security:

### Dependency Management
- **Zero production dependencies** — The CLI uses only Node.js built-in modules (`fs`, `path`, `url`, `os`, `readline`)
- **Dependabot** — Weekly automated dependency updates for npm packages and GitHub Actions
- **Dependency Review** — Pull requests are scanned for risky dependency changes (fail on `moderate`+ severity)
- **Denied licenses** — AGPL-3.0 and GPL-2.0 dependencies are blocked

### Security Scanning
- **Socket.dev** — Real-time supply chain security monitoring with alerts for shell access, filesystem access, typosquatting, and unmaintained packages
- **CodeQL Advanced** — Automated vulnerability scanning on every push and PR (JavaScript/TypeScript and Actions languages)
- **OpenSSF Scorecard** — Continuous supply chain security scoring with results published to GitHub Security

### Release Security
- **npm Provenance** — All releases include provenance attestations via OIDC Trusted Publishing
- **Signed releases** — GitHub releases are signed and verified
- **Branch protection** — All changes to `main` require a pull request review

### Sandboxed Execution
- **No shell access** — Does not use `node:child_process` or spawn system shells
- **No arbitrary code execution** — No `eval()`, `Function()`, or similar dynamic code execution

## Security Best Practices for Contributors

- Always review dependency changes before merging
- Run `npm audit` regularly to check for vulnerabilities
- Run `npm test` and `npm run lint` before submitting PRs
- Report security vulnerabilities via email (see above)