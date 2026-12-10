# Jewel (JWL) — Lab Notes & Token Summary

**Status: testnet experiment. JWL has no real-world value and is not an investment.**

## What JWL is
Jewel (ticker: JWL) is a meme token launched on the Kenomic platform (Arbitrum Sepolia testnet) on 5 December 2026. It was designed with Keni, Kenomic's AI design agent, as a hands-on experiment in token design, simulation, and bonding-curve mechanics.

The name and theme come from a true story: in 2019 the creator lost access to an earlier token position because of a record-keeping failure — the lesson "count what comes in, count what goes out, never trust the label" became the design philosophy behind JWL: transparent parameters, everything verifiable on-chain.

## Token facts (as launched — immutable)
- Network: Arbitrum Sepolia (testnet)
- Platform: Kenomic bonding curve (graduates to Uniswap V4 at $100k raised)
- Total supply: 1,000,000,000 JWL (fixed)
- Recorded opening price: $1.00 per token (opening FDV $1.00B — see "Lessons" below)
- Owner allocation: 10%, vesting over 12 months, starting 5 Dec 2026
- Trading currency: K2USD (testnet)
- Creator fee: 1% of trades, paid to the creator wallet

## Simulation record
Before launch, the design was stress-tested in Kenomic's simulator (1,650 paths, 3 years):
- **TEI score: 50/100 (Grade D)** — "high risk under stress"
- Weakest metrics: Liquidity coverage 0.0 (critical), Price resilience 26.4, Team selling 32.8
- Root cause (confirmed with Keni after the run): the simulation recorded a $1 opening price, so the launch FDV was $1 billion against a fixed $100k pool — a scale mismatch that crushed the liquidity score.

## Lessons applied to the next design
Analysis with Keni produced a corrected recipe for future launches:
- Opening FDV $250k (at 1B supply: $0.00025) → estimated liquidity coverage ≈ 86/100
- Keep owner share at 10%, extend linear vesting to 48 months
- Team selling is a market-absorption metric, not a lockup metric — vesting changes alone do not fix it

## Disclaimer
JWL exists only on a test network. It is not sold, promoted, or offered as an investment, and testnet tokens cannot be redeemed for anything of value. This document is a public lab notebook for an educational experiment.
