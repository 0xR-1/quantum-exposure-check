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

On Solana the address is an Ed25519 public key, so the key is always visible. Any funded Solana address is shown as exposed by design. Data comes from public Solana RPC endpoints, including USDT and USDC token accounts.

## Tron

Tron uses the same signature type as EVM. The key is revealed by the first outgoing transaction. Data comes from the public TronGrid API, including the earliest outgoing transaction and the USDT balance.

## Scam check

A pattern check that adds points for known red flags: brand names on unofficial domains, migration and upgrade wording, risky domain endings, punycode, raw IP addresses, many hyphens, missing HTTPS, requests for recovery phrases, requests to sign messages or approvals, and pressure language. 50 points or more is high risk, 20 to 49 is suspicious. It is not a guarantee.

## Limits

- Public explorers do not always link early P2PK outputs to an address. Addresses from 2009 and 2010 should be treated as exposed.
- Only native coins, USDT and USDC are checked.
- Results depend on public data services being available and correct.
