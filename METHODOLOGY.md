# Methodology

This page explains how each result is decided, what data is used, and where the limits are.

## The core idea

A wallet is at quantum risk when its public key is visible on-chain while it still holds funds. Most address types only publish a hash of the public key until the first spend. Some publish the key directly.

## Address validation

Before any check, the address checksum is verified: Base58Check for legacy Bitcoin, Litecoin and Tron addresses, Bech32 and Bech32m for SegWit and Taproot, and EIP-55 for mixed-case EVM addresses. A typo is reported instead of checking a different address.

## Bitcoin and Litecoin

Data: address statistics and recent transactions from mempool.space (Bitcoin), blockstream.info (Bitcoin backup) and litecoinspace.org (Litecoin).

| Condition | Result |
|---|---|
| Balance is zero | Empty |
| The address received old P2PK outputs | Exposed by design (P2PK) |
| Bitcoin address active in 2009 or 2010 and holds funds | Early-era address, treated as exposed |
| Address is Taproot (P2TR) and holds funds | Exposed by design (Taproot) |
| The address has spent before and still holds funds | Exposed by reuse |
| The address holds funds and has never spent | Public key hidden |

"Key visible since" shows the oldest confirmed spend found, or for Taproot the oldest confirmed payment to the address, since Taproot shows the key as soon as funds arrive. The tool reads up to about 225 past transactions. For addresses with a longer history, the key may have been visible earlier, the date is shown as "at least", and a note says so.

## EVM networks

Data: public RPC endpoints for Ethereum, BNB Chain, Base, Arbitrum, Optimism and Polygon. For each network the tool reads the transaction count, the native balance, the contract code and the USDT, USDC, DAI and USDe balances where those tokens exist.

| Condition | Result |
|---|---|
| Contract code on any network | Smart contract account |
| Sent transactions and holds funds | Exposed by use |
| Sent transactions, no funds found | Exposed, but empty |
| No transactions sent, some networks did not respond | Incomplete check |
| Holds funds, never sent a transaction | Public key hidden |
| No funds, no transactions | Unused account |

One key controls the same address on every EVM network, so an outgoing transaction on any network exposes the key on all of them.

## Solana

On Solana the address is an Ed25519 public key, so the key is always visible. An address holding SOL or any token is shown as exposed by design. Data comes from public Solana RPC endpoints. USDT and USDC are valued in dollars. All other SPL tokens (Token and Token-2022 programs) are counted, so a wallet holding only other tokens is still treated as funded.

## Tron

Tron uses the same signature type as EVM. The key is revealed by the first outgoing transaction. Data comes from the public TronGrid API, including the earliest outgoing transaction. USDT is valued in dollars. Other TRC-20 tokens are counted, so a wallet holding only other tokens is still treated as funded.

## Scam check

A pattern check that adds points for each red flag it finds. The total is capped at 100.

| Signal | Points |
|---|---|
| Asks for a recovery phrase or private key | 60 |
| Brand name plus migration or upgrade wording on an unofficial domain | 50 |
| Asks to sign a message, permit or approval in a wallet or upgrade context | 50 |
| Look-alike of a known brand domain (for example metamsk, rnetamask) | 50 |
| Punycode domain (xn--) | 40 |
| Raw IP address instead of a domain | 35 |
| Brand name on an unofficial domain | 30 |
| Asks to connect a wallet as part of an upgrade | 25 |
| Risky domain ending (.xyz, .top, .click and similar) | 20 |
| "ZK" combined with quantum safety wording, on an unofficial link or with migration, claim or connect wording | 25 |
| Urgency or fear language | 20 |
| Migration or upgrade wording without a brand | 15 |
| No HTTPS | 15 |
| Two or more hyphens in the domain | 10 |

| Total | Result |
|---|---|
| 50 or more | High risk |
| 20 to 49 | Suspicious |
| Below 20 | No strong signals |

A pasted recovery phrase that passes the BIP-39 checksum is cleared and reported immediately, with no score. A known official domain is marked as such. It is a pattern check, not a guarantee.

## Network readiness

Each network is scored out of 100 from five checks.

| Check | Points |
|---|---|
| Stage: mainnet opt-in / testnet / proposal / research / no plan | 40 / 25 / 15 / 5 / 0 |
| Usable today: natively / experimental only / no | 15 / 5 / 0 |
| Key visible: after first spend / depends on address type / always | 20 / 10 / 0 |
| Change key without moving funds: yes / partly / no | 15 / 8 / 0 |
| A post-quantum scheme has been chosen | 10 |
| Relies on zero-knowledge proofs built on elliptic curves (for example Groth16, Halo 2, Bulletproofs+) | minus 10 |

| Tier | Rule |
|---|---|
| Ready | Post-quantum accounts are usable natively on mainnet |
| Building | Running on testnet, or on mainnet in a limited, experimental way |
| On paper | A written proposal exists, nothing runs yet |
| Dormant | Research only, or no plan |

Zero-knowledge proofs are not automatically quantum-safe. SNARKs built on elliptic curves could be broken by a large quantum computer, which would allow fake proofs. STARKs and other hash-based proofs are considered quantum-resistant. The proof system is shown for networks that rely on ZK proofs.

The tier shows how far a network has gone. The score adds the details, so a Building network can score higher than a Ready one. "Ready" means post-quantum accounts are available, not that existing wallets are protected: holders still need to create one and move funds.

Inputs come from each network's public proposals, release notes and announcements, cross-checked with public trackers such as DefiLlama, and are reviewed by hand. The review date is shown on the page. Readiness is not a price prediction or investment advice.

## Data sources and backups

| Network | Primary | Backup |
|---|---|---|
| Bitcoin | mempool.space | blockstream.info |
| Litecoin | litecoinspace.org | none |
| Each EVM network | publicnode.com RPC | official or well-known public RPC |
| Solana | publicnode.com RPC | api.mainnet-beta.solana.com |
| Tron | TronGrid | none |

If one EVM network fails, the others still run and the result says "Incomplete check" when that could change the answer.

## Limits

- Public explorers do not always link early P2PK outputs to an address. Addresses from 2009 and 2010 should be treated as exposed.
- EVM checks value native coins, USDT, USDC, DAI and USDe. Other ERC-20 tokens are not seen, because public RPC endpoints cannot list every token an address holds.
- Solana and Tron count all tokens but only value USDT (and USDC on Solana).
- Results depend on public data services being available and correct.
