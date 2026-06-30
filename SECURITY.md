# Security Policy

## Project Status

This repository is an academic implementation and portfolio project. It is not independently audited and should not be used as production cryptographic software.

## Supported Versions

Security notes apply to the current `main` branch. Older commits are kept for project history and may not receive updates.

## Reporting a Vulnerability

If you find a vulnerability or a sensitive file accidentally committed to this repository, please contact the repository owner privately before opening a public issue. Include:

- affected file or component,
- short reproduction steps or explanation,
- potential impact,
- whether any secret, credential, certificate, or private key appears to be exposed.

Do not include real credentials, private keys, or exploit payloads in public issues.

## Limitations

- The project is intended as the X25519 baseline comparison for a portfolio project.
- The code has not been independently audited.
- The implementation should not be used to protect real production data.
- Debug builds must not print or log cryptographic material.

If a real secret is ever committed, rotate it with the relevant provider. Removing it from the current tree is not enough because Git history may still contain the value.
