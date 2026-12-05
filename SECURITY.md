# Security Policy

## Scope

Quantum Exposure Check is a static, read-only web page. It has no server, no database and no accounts. It never asks for a seed phrase, private key, wallet connection or signature.

Issues that matter most:

- Any way to make the page send data somewhere other than the listed data sources
- Any way to inject script or HTML into the page
- Any result that tells a user an exposed address is safe
- Any change that could trick users into entering secrets

## Reporting a vulnerability

Please do not open a public issue for security problems.

Use GitHub's private vulnerability reporting on this repository (Security tab, then "Report a vulnerability"). Include the steps to reproduce, the browser you used, and what you expected to happen.

You will get a reply as soon as possible. Valid reports will be fixed and credited in the changelog unless you prefer to stay anonymous.

## Built-in protections

- Content Security Policy that only allows connections to the listed data sources
- The page script is pinned by its SHA-256 hash
- No referrer is sent to external services
- All results are rendered as plain text, never as HTML
- Pasted recovery phrases are detected in the browser and cleared without being sent anywhere
