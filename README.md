# ElyDivergence

CoinGecko spot vs Elysium EL1Read mark/oracle divergence alerts, with on-chain snapshots recorded on Elysium testnet.

## Status

Pre-window planning repository for the Elysium Precompiles Hackathon (building: 21 January–4 February 2027). This README and the repository setup are existing/pre-window work, disclosed as such. Product code, deployment, demo, and video will be built and committed during the official build window.

## Problem

HyperCore mark and oracle prices can diverge from external spot prices. Traders and vault operators need an early, auditable signal when that gap exceeds a threshold, instead of discovering it after liquidation or mispricing risk has grown.

## Planned product

- Read HyperCore mark/oracle prices through the Elysium EL1Read precompile (`0x0000000000000000000000000000000000000813`, `markPx(uint32)`, `oraclePx(uint32)`).
- Fetch CoinGecko spot and 24h change data for the same assets; list every endpoint used in the final submission.
- Compute divergence in basis points, show a live alert state, and let the user set a threshold.
- Record a snapshot on Elysium testnet (chain 99801) through a small contract that re-reads EL1Read on-chain and emits the CoinGecko price, mark/oracle prices, divergence, and threshold as an event.
- Zero-capital stack: public testnet RPC, testnet faucet, GitHub Pages hosting, free CoinGecko access. No mainnet funds.

## Bounty

CoinGecko bounty — Best DeFi Protocol Powered by the CoinGecko API. CoinGecko data drives the core decision: whether a divergence alert fires and whether a snapshot is worth recording on-chain.

## Build-window checklist

- [ ] Confirm EL1Read interface and asset indexes against live testnet
- [ ] Claim/verify CoinGecko API access and document endpoints
- [ ] Build single-page demo and publish on GitHub Pages
- [ ] Deploy snapshot contract to Elysium testnet and link a sample transaction
- [ ] Record demo video (max 3 minutes)
- [ ] Complete TAIKAI submission before 4 February 2027, 23:59 ET, naming the CoinGecko bounty

## Links

- Hackathon: https://taikai.network/kinetiq/hackathons/ElysiumPrecompilesHackathon
- Elysium docs: https://elysium.kinetiq.xyz/docs/what-is-elysium
- Testnet faucet: https://testnet.elysium.kinetiq.xyz/faucet
- Testnet explorer: https://testnet.elysium.kinetiq.xyz/explorer
