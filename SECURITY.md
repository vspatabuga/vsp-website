# Security Policy

## Reporting a Vulnerability
If you discover a security issue, open a GitHub Issue with the `security` label or email `sc@vspatabuga.io`.
Please include:
- Steps to reproduce
- Affected components (Astro pages, config, etc.)
- Proof-of-concept if available

We aim to respond within 48 hours and coordinate disclosure once a fix is confirmed.

## Supported Versions
- Astro 3.x and Node.js 20.
- NPM lockfile is maintained for consistent builds.

## Dependency management
- Dependabot is enabled for npm packages (`package-lock.json`).
- Avoid committing secrets (`.env`, `.log`, `node_modules/`).
