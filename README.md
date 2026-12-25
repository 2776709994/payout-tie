# PayoutTie

**Reconcile Stripe & Shopify Payments CSV exports to your bank deposits down to the exact cent. Export balanced QuickBooks Online & Xero journal entries — 100% locally in your browser.**

- **Live Free Web App:** https://2776709994.github.io/payout-tie/

![PayoutTie preview](preview.png)
- **Zero uploads:** Every CSV stays in browser memory. Zero backend servers, zero OAuth/API tokens, zero data leaves your computer.
- **Exact integer-cent math:** No floating-point rounding bugs (`gross - fee === net` verified on every row).
- **Handles messy year-end reality:** Duplicates across overlapping exports, refunds, chargebacks/disputes (+$15 dispute fees), standalone `stripe_fee` rows, cross-period timing shifts, multi-currency isolation, and unsettled year-end charges held in Clearing.

## Supported Inputs
1. **Stripe Itemized Payout Reconciliation / Activity CSV** (`balance_transaction_id`, `gross`, `fee`, `net`, `automatic_payout_id`, ...)
2. **Stripe Balance History CSV** (auto-detects integer cents vs decimal dollars, with manual toggle)
3. **Shopify Payments Payout Transactions CSV** (`Transaction Date`, `Type`, `Order`, `Amount`, `Fee`, `Net`, `Payout ID`, ...)
4. **Optional Bank Statement CSV** (`Date`, `Amount`, `Description`, optional `Reference` / `Currency`)

## Free Web App vs. Pro Offline Bundle

| Feature | Free Web App | Pro Offline Bundle ($29 one-time) |
| --- | :---: | :---: |
| Unlimited CSV upload & tie-out inspection | Yes | Yes |
| Demo Q4 2026 dataset (Stripe + Shopify + Bank) | Yes | Yes |
| Duplicate, fee mismatch, bank missing & dispute flags | Yes | Yes |
| QBO Journal Entry CSV & Xero Manual Journals CSV | 1 payout export | **Unlimited full-year batch** |
| Xero Bank Statement (Clearing) CSV | — | Yes |
| Tie-Out Summary & Exceptions CSV | — | Yes |
| Saved Chart of Accounts JSON Presets | — | Yes |
| Air-gapped standalone `PayoutTie-Pro.html` | — | Yes |
| Zero-dependency `payout_tie.py` batch CLI | — | Yes |

## Local Development & Verification

```bash
node --test test_engine.mjs
python build.py
python verify_ui.py
```

*Informational bookkeeping helper — always review mapped accounts and tax rates before posting journals.*
