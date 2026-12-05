# Quantum Exposure Check

**Is your wallet quantum exposed?** Paste any Bitcoin or EVM address and see whether its public key is already visible on-chain.

**Live tool:** https://0xr-1.github.io/quantum-exposure-check/

![Quantum Exposure Check](og.png)

## Why it matters

Bitcoin and EVM wallets sign transactions with elliptic curve keys. A large enough quantum computer could, in theory, derive a private key from a public key.

Most addresses only show a hash of the public key until the first time they spend. After that, the key is public forever. This tool shows which side of that line an address is on.

No quantum computer can break these signatures today. The point is to understand your exposure early, while there is time to act calmly.

## Features

**Wallet check**
- Bitcoin: Legacy (P2PKH), Script (P2SH), Native SegWit (P2WPKH / P2WSH) and Taproot (P2TR)
- EVM: Ethereum, BNB Chain, Base, Arbitrum, Optimism and Polygon, checked together, because one key controls the same address on every EVM chain
- Detects address reuse, Taproot key exposure, old P2PK outputs and smart contract accounts
- Clear next steps for every result
- Share a result with a link that opens the same check

**Scam check**
- Flags fake "quantum upgrade" and "migration" links and messages
- Looks for brand impersonation, risky domains, punycode, raw IPs, requests for recovery phrases and pressure tactics

**Guide**
- Short overview of NIST post-quantum standards (ML-KEM, ML-DSA, SLH-DSA)
- Where Bitcoin (BIP-360) and Ethereum stand on post-quantum migration
- Good habits you can apply today

## Languages

English, العربية, 中文, Türkçe, हिन्दी, বাংলা and Українська. The tool picks your browser language automatically, and you can switch anytime from the language menu. Arabic is shown right to left.

## Results

| Result | Meaning |
|---|---|
| 🟢 Public key hidden | Funds received, never spent. Only a hash is on-chain. |
| 🟡 Exposed by reuse | The address has spent before and still holds funds. |
| 🔴 Exposed by design | Taproot or old P2PK outputs show the key directly. |
| ⚪ Empty | No balance, nothing at risk right now. |

## Privacy

- Read-only. It never asks for a seed phrase, private key or wallet connection.
- Runs entirely in your browser. Nothing you enter is stored or sent anywhere except public blockchain APIs.
- If you paste a list of words by mistake, the tool warns you instead of sending it.
- Shared links keep the address after `#`, so it stays in the browser and is never sent to the site's server.

## Data sources

- Bitcoin: [mempool.space](https://mempool.space) API, with [blockstream.info](https://blockstream.info) as backup
- EVM: public RPC endpoints for Ethereum, BNB Chain, Base, Arbitrum, Optimism and Polygon

If every source is unreachable, the tool says so. It never shows estimated or placeholder data.

## Limitations

- Very early Bitcoin coins held in P2PK outputs are not always linked to an address by public explorers. Addresses from 2009 to 2010 should be treated as exposed.
- EVM checks cover native balances only, not tokens.
- The scam check is a pattern check, not a guarantee.

## Run locally

It is a single HTML file. Download `index.html` and open it in any modern browser.

## Disclaimer

For information and education only. Not financial or security advice.

## License

[MIT](LICENSE)
