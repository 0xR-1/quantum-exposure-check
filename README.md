# Quantum Exposure Check

**Is your wallet quantum exposed?** Paste any Bitcoin, Litecoin, EVM, Solana or Tron address and see whether its public key is already visible on-chain.

**Live tool:** https://0xr-1.github.io/quantum-exposure-check/

![Quantum Exposure Check](og.png)

## Why it matters

Crypto wallets sign transactions with elliptic curve keys (ECDSA, Schnorr, EdDSA). A large enough quantum computer could, in theory, derive a private key from a public key.

Most Bitcoin, EVM and Tron addresses only show a hash of the public key until the first time they spend. After that, the key is public forever. On Solana, the address is the public key itself. This tool shows where an address stands.

No quantum computer can break these signatures today. The point is to understand your exposure early, while there is time to act calmly.

## Features

**Wallet check**
- Bitcoin: Legacy (P2PKH), Script (P2SH), Native SegWit (P2WPKH / P2WSH) and Taproot (P2TR)
- EVM: Ethereum, BNB Chain, Base, Arbitrum, Optimism and Polygon, checked together, because one key controls the same address on every EVM chain
- Litecoin, Solana and Tron
- Shows since when a key has been visible, with a link to the transaction that revealed it
- Native balances plus USDT, USDC, DAI and USDe on EVM, and USDT and USDC on Solana and Tron, so a stablecoin-only wallet is not shown as empty
- Validates address checksums (Base58Check, Bech32, Bech32m, EIP-55) so typos are caught before checking
- Flags Bitcoin addresses active in 2009 or 2010 as early-era and exposed
- Detects address reuse, Taproot key exposure, old P2PK outputs and smart contract accounts
- Says "Incomplete check" when a network does not respond, instead of guessing
- Check up to 20 addresses at once, one per line
- Share a link that opens the same check, save a result image, copy a text report, or export JSON and CSV

**Scam check**
- Flags fake "quantum upgrade" and "migration" links and messages
- Detects brand impersonation, look-alike domains, risky domains, punycode, raw IPs, pressure tactics, requests for recovery phrases and requests to sign messages, permits or approvals
- Flags "ZK quantum-safe upgrade" style lures
- Works with messages in all supported languages

**Networks**
- Readiness radar for 39 networks, scored out of 100 with our own method
- Four tiers: Ready, Building, On paper, Dormant
- For every network: stage, key visibility, key change without moving funds, chosen post-quantum scheme, and what a holder should do now
- Next milestones with dates
- Proof system for networks that rely on zero-knowledge proofs, with curve-based ZK scored lower
- Every wallet result also shows the readiness of its network
- Direct link: `#networks`

**Guide**
- NIST post-quantum standards: ML-KEM, ML-DSA, SLH-DSA, FN-DSA and HQC
- The official NIST timeline: ECDSA and EdDSA deprecated after 2030 and disallowed after 2035
- Where Bitcoin (BIP-360), Ethereum and Solana stand
- Why ZK proofs are not automatically quantum-safe (STARK vs SNARK), including the BN254 warning
- Why "harvest now, decrypt later" is a different risk from blockchain signatures

## Results

| Result | Meaning |
|---|---|
| 🟢 Public key hidden | Funds received, never spent. Only a hash is on-chain. |
| 🟡 Exposed by reuse / use | The address has spent before and still holds funds. |
| 🔴 Exposed by design | Taproot, old P2PK outputs and Solana show the key directly. |
| ⚪ Empty / Unused / Incomplete | Nothing at risk right now, or not enough data to decide. |

## Languages

English, العربية, 中文, Türkçe, हिन्दी, বাংলা and Українська. The tool picks your browser language automatically, and you can switch anytime. Arabic is shown right to left.

## Privacy and security

- Read-only. It never asks for a seed phrase, private key, wallet connection or signature.
- Runs entirely in your browser. Nothing you enter is stored or sent anywhere except public blockchain APIs.
- If you paste a recovery phrase by mistake, the tool checks it against the BIP-39 word list and checksum inside your browser, clears the field and warns you. Nothing is sent.
- Shared links keep the address after `#`, so it stays in the browser and is never sent to the site's server.
- A strict Content Security Policy only allows connections to the listed data sources, and the page script is pinned by hash.
- No referrer is sent to any data source.
- The data services can see your IP address when you run a check, like any website. Use a VPN or Tor Browser if you want more privacy.

## Install as an app

On mobile, open the site and choose "Add to Home Screen". It works like an app and loads instantly on the next visit.

## Data sources

- Bitcoin: [mempool.space](https://mempool.space) API, with [blockstream.info](https://blockstream.info) as backup
- EVM: public RPC endpoints for each network
- Solana: public Solana RPC endpoints
- Litecoin: [litecoinspace.org](https://litecoinspace.org) API
- Tron: [TronGrid](https://www.trongrid.io) public API

If every source is unreachable, the tool says so. It never shows estimated or placeholder data.

## Limitations

- Very early Bitcoin coins held in P2PK outputs are not always linked to an address by public explorers. Addresses from 2009 to 2010 should be treated as exposed.
- EVM checks value USDT, USDC, DAI and USDe. Other ERC-20 tokens are not seen. Solana and Tron count every token but only value stablecoins.
- The scam check is a pattern check, not a guarantee.

## Run locally

Download `index.html` and open it in any modern browser.

## More

- [How results are decided](METHODOLOGY.md)
- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## Disclaimer

For information and education only. Not financial or security advice.

## License

[MIT](LICENSE)
