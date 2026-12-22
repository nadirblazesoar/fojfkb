> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# BSC Arbitrage Scanner

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: 100% Free & Open Source](https://img.shields.io/badge/Status-100%25%20Free%20%26%20Open%20Source-gold)](LICENSE)

[![CI](https://github.com/arbincept/bsc-arbitrage-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/arbincept/bsc-arbitrage-scanner/actions/workflows/ci.yml)

![Study routes after gas, slippage and token taxes — BSC Arbitrage Scanner by Lukecele](docs/assets/social-card.svg)

**Inspect quoted arbitrage spreads once gas, slippage, and token taxes are taken into account.**

Created and maintained by **[Luca Celebrano · @Lukecele](https://github.com/Lukecele)**, founder of [Arbitrage Inception](https://github.com/arbincept).

**[Quick start](#quick-start)** · **[Follow Lukecele](https://github.com/Lukecele)** · **[Contribute](#contribute)** · **[MIT license](LICENSE)**

</div>

> [!TIP]
> **Did this arbitrage simulation engine come in handy?**  
> If the scanner is useful for your DEX routing research or trading telemetry, please **star this repository** using the button in the top-right corner of GitHub. Every star helps keep the scanner maintained and open source.


## What it does

A small Python research tool that studies a **WBNB → token → WBNB** quote cycle on BNB Smart Chain.

| Input | Purpose |
| :--- | :--- |
| **KyberSwap** | Buy and sell route quotes, plus a route-build check. |
| **GoPlus** | Reported buy/sell taxes and token security flags. |
| **DexScreener** | Reported liquidity across token pairs. |
| **Public token lists** | Tokens to scan, alongside the configured ARB INC token. |

Before comparing a quote against an alert threshold, the scanner adjusts the quoted output for taxes, a slippage buffer, and estimated gas. Requests are made synchronously over HTTP, and the tool never signs or broadcasts transactions.

## Quick start

You will need **Python 3.10+** and network access to the data providers.

```bash
git clone https://github.com/arbincept/bsc-arbitrage-scanner.git
cd bsc-arbitrage-scanner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scanner.py
```

Windows users should activate the environment with `.venv\Scripts\activate` instead.

Scanning progress appears in the terminal. Whenever a quote cycle clears the configured threshold and the route-build checks, the scanner prints an alert listing estimated taxes, gas, ROI, and route paths. Press **Ctrl+C** to stop. No wallet or private key is needed.

### Terminal example

**This is an illustrative layout, not captured output.** The labels below have been simplified into English, and anything inside brackets is a placeholder rather than a measured result. At the moment, the scanner prints its alert labels in Italian.

```text
Scan: [time] [index/total] [symbol]
Input: 0.005 BNB (default)

When the alert conditions pass:
Liquidity: [reported USD]
Token taxes: buy [rate] / sell [rate]
Slippage buffer: 0.5% (default)
Estimated gas: [BNB]
Estimated net ROI: [percent] / [BNB]
Buy path: [DEX] -> [DEX]
Sell path: [DEX] -> [DEX]
```

Liquidity and tax figures come from the data providers. Gas is derived by combining estimates from both quote legs, while net ROI compares the adjusted return against the input. Paths list the exchanges that the aggregator returned. For an alert to fire, both route-build checks must also pass and the two-minute per-token cooldown must have elapsed. Before reading anything into the output, see [Read the estimates correctly](#read-the-estimates-correctly).

## Configure your research

Adjust the constants near the top of [scanner.py](scanner.py):

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| `BNB_INPUT_AMOUNT` | `0.005` | Simulated input size in BNB. |
| `MIN_PROFIT_PCT` | `1.0` | Minimum estimated net ROI percentage for an alert. |
| `SLIPPAGE_BUFFER_PCT` | `0.5` | Buffer deducted from quoted output. |
| `MIN_POOL_LIQUIDITY_USD` | `500` | Lower bound applied when reported liquidity is positive. |
| `MAX_ALLOWED_TAX_PCT` | `10.0` | Maximum reported buy or sell tax percentage. |
| `ARB_INC_TOKEN` | Defined in source | Token always included in the scan list. |

## Read the estimates correctly

The model applies buy tax before requesting the return quote, then deducts sell tax, slippage, and gas from the return amount. An alert describes a **theoretical quoted opportunity**, not realized profit.

- Quotes are fetched at different times and may change before execution.
- A successful route-build response does not prove a transaction would succeed or be profitable.
- Missing security data currently falls back to default values, and zero/unknown liquidity does not trigger the positive-liquidity filter. Missing data must not be read as a clean security result.
- Security results are cached for the process lifetime; liquidity is cached for 15 minutes.

These limits make the scanner useful for studying routing and cost assumptions, with further verification required before acting on an alert.

## Explore the code

The implementation lives in [scanner.py](scanner.py). Start with `evaluate_token` for the scan flow, `calculate_trade_metrics` for the pure cost model, `get_token_security` and `get_token_liquidity` for provider handling, and `verify_kyber_executable` for the route-build check.

Dependencies are declared in [requirements.txt](requirements.txt). The deterministic cost-model checks run with the Python standard library and do not call external providers:

```bash
python -m unittest discover -s tests -p 'test_*.py'
```

## Contribute

Reproducible bug reports, clearer documentation, and focused improvements are welcome. Start with an [issue](https://github.com/arbincept/bsc-arbitrage-scanner/issues) describing the behavior, environment, and expected result. Include the relevant checks with a pull request.

For sensitive reports, use the organization's [security policy](https://github.com/arbincept/.github/blob/main/SECURITY.md).

## More from Lukecele

This project is part of an independent ecosystem built by **[Luca Celebrano (@Lukecele)](https://github.com/Lukecele)**.

[Arb-Inc All-in-Dex](https://github.com/arbincept/Arb-Inc-All-in-Dex) · [Inception Flap Scanner](https://github.com/arbincept/inception-flap-scanner) · [Arbitrage Inc Earn](https://github.com/arbincept/arbitrage-inc-earn)

If this project helps you, **[give it a star](https://github.com/arbincept/bsc-arbitrage-scanner)** and **[follow Lukecele](https://github.com/Lukecele)** for future builds. [Sponsorship](https://github.com/sponsors/Lukecele) helps support ongoing work.

[Telegram](https://t.me/ArbitrageInception) · [Updates on X](https://x.com/Arbitrageincept) · [MIT license](LICENSE)


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
