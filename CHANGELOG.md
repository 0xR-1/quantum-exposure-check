# Changelog

## 1.6.1

- ZK guide card: added the Ethereum Foundation BN254 warning of 6 Dec 2026 (insecure even against non-quantum attackers; Ethereum L1 and regular wallets not affected)

## 1.6.0

- New Networks tab: readiness radar for 39 networks with our own score and four tiers
- What to do now for holders of each network
- Next milestones list
- Wallet results show the readiness of their network
- `#networks` link opens the tab directly
- Proof system shown for ZK networks, curve-based ZK proofs lower the score
- Guide: why ZK is not automatically quantum-safe
- Scam check: flags "ZK quantum-safe upgrade" lures

## 1.5.2

- Green results now say clearly that they only cover quantum exposure, not phishing, malware or risky approvals
- Accessibility: results are announced to screen readers, focus moves to the result, reduced motion is respected
- Added CONTRIBUTING.md

## 1.5.1

- Solana: counts every SPL token, so a wallet holding only other tokens is no longer shown as empty
- Tron: counts every TRC-20 token the same way
- Methodology: scam score table, data sources and backups, updated limits

## 1.5.0

- Address checksum validation (Base58Check, Bech32, Bech32m, EIP-55), so a typo is caught before any check runs
- DAI and USDe balances on EVM networks
- Bitcoin addresses active in 2009 or 2010 are flagged as early-era and treated as exposed
- Privacy hint under the input, with a note about VPN and Tor Browser

## 1.4.0

- New warm orange look with higher text contrast
- Common questions section
- Links to the source code, methodology, security policy and changelog on the page
- Official source links on the standards cards and a last updated date
- Batch results can be exported as CSV
- Scam check detects look-alike domains such as metamsk or rnetamask

## 1.3.1

- Bitcoin and Litecoin: reads up to about 225 past transactions to find an older reveal date
- Taproot: key visible since the first time the address received funds, not the first spend
- Shows a note when an address has more history than was checked

## 1.3.0

- Added Litecoin support
- Shows since when a public key has been visible, with a link to the revealing transaction (Bitcoin, Litecoin, Tron)
- Real BIP-39 recovery phrase detection with checksum validation, in both tabs
- Privacy note about IP visibility to data services
- Added METHODOLOGY.md, SECURITY.md and this changelog

## 1.2.0

- Added Solana and Tron
- USDT and USDC balances on every EVM network, Solana and Tron
- Batch check for up to 20 addresses
- Save a result image, export JSON
- "Incomplete check" when a network does not respond
- Scam check detects requests to sign messages, permits and approvals
- Guide: NIST timeline, FN-DSA, HQC, EIP-7702, Solana, harvest now decrypt later
- Content Security Policy and no-referrer policy
- Installable as an app

## 1.1.0

- Seven languages: English, Arabic, Chinese, Turkish, Hindi, Bengali, Ukrainian
- Arbitrum, Optimism and Polygon
- Shareable result links

## 1.0.0

- First release: Bitcoin and EVM exposure check, scam check and guide
