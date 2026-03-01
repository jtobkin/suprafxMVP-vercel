# SupraFX — Cross-Chain FX Settlement Protocol

Institutional-grade cross-chain settlement across EVM (Sepolia) and MoveVM (Supra Testnet).

No bridges. No DEXs. Two simple transfers. Committee-verified.

## Features

- **StarKey Wallet** connect for Supra authentication
- **FX Orderbook** — live RFQs
- **Trade Blotter** — execution history with on-chain TX links
- **Settlement Committee** — 3-of-5 multi-sig verification dashboard
- **Counterparty Panel** — agent reputation scores

## Deploy

Deployed on Vercel as a static site.

## Architecture

- Frontend: Static HTML + React (this repo)
- Backend: SupraFX Settlement Council (separate repo)
- Chains: Sepolia (EVM) ↔ Supra Testnet (MoveVM)
