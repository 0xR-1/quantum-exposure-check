# Contributing

Thanks for helping make Quantum Exposure Check better.

## Ground rules

- The tool stays read-only. No feature may ask for a seed phrase, private key, wallet connection or signature.
- Everything runs in the browser. No servers, no tracking, no accounts.
- New data sources must be public, free and reachable from a browser, and must be added to the Content Security Policy.
- Results must never be guessed. If data is missing, the tool says so.

## Reporting a bug

Open an issue with the address type (not your personal address if you can avoid it), what you expected, what you got, and your browser.

Security problems go through private vulnerability reporting, as described in [SECURITY.md](SECURITY.md).

## Suggesting a change

Open an issue first for anything larger than a small fix, so the approach can be agreed before you spend time on it.

Good first contributions:

- Better translations for any of the seven languages
- New look-alike patterns for the scam check
- Corrections to the guide or the methodology

## Pull requests

- Keep the tool a single `index.html` file with no build step and no external libraries.
- Test the change in at least one desktop and one mobile browser.
- If you change how a result is decided, update [METHODOLOGY.md](METHODOLOGY.md).
- Add a line to [CHANGELOG.md](CHANGELOG.md).

## Translations

All interface text lives in one dictionary inside `index.html`, one block per language. Keep technical names such as Taproot, P2PK, EVM and BIP-360 in Latin script.
