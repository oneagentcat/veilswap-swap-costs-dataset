# VeilSwap Swap-Costs Dataset (CC0)

Real, measured swap costs from a live no-KYC instant-swap aggregator. Every row is an actual quote captured during production measurement runs across competing liquidity providers - not backtests, not marketing numbers.

**License: CC0 - public domain. Cite it, fork it, use it anywhere, no attribution required.**

## Live data (always current)
- CSV: https://veilswap.io/data/latest.csv
- Methodology: https://veilswap.io/blog/what-a-no-kyc-swap-actually-costs-december-8
- Source product: https://veilswap.io (no-account instant swaps with native Monero and Zcash; every order publicly verifiable at /verify)

## Columns
- measured_at - UTC timestamp of the captured quote
- corridor - from-chain-asset -> to-chain-asset
- usd_in - notional USD amount quoted
- amount_from - quoted input amount (source asset)
- provider - liquidity provider compared (changenow, fixedfloat, exolix, baltex, ...)
- to_amount / out_usd - quoted output amount and its USD value
- cost_bps - all-in cost in basis points vs CoinGecko spot (spread + network + service fees)
- winner - cheapest provider on that quote
- spot / spot_source - spot reference used
- note - free-form annotation

## Why this exists
No-KYC swap services quote all-in costs that are hard to compare because providers split the cost between spread and fees differently. cost_bps normalizes everything into one number vs spot, so content creators, auditors and privacy researchers can cite one figure per corridor. Updated continuously from production measurement runs.
