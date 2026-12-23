# India E-commerce Orders & Returns Analysis

## Business Problem
Which products, regions, and payment methods drive revenue and returns?
The goal is to identify where returns concentrate and what operational factors
(late delivery, COD, city tier) are associated with higher return rates.

## Data
- Source: Kaggle — India E-commerce Orders & Returns (2024–2026)
- Size: 165,157 rows × 56 columns (order-item level)
- Note: Synthetic dataset, safe for portfolio use

## Cleaning & Validation Decisions
All checks were run in Python (pandas). Full log: `data_quality_report.xlsx`.

| Check | Result | Decision |
|---|---|---|
| Return logic consistency | 0 mismatches | Verified — blanks are conditional |
| `shipped_datetime` blanks (7,016) | 100% Cancelled orders | Conditional — left as-is |
| `delivered_datetime` blanks (8,853) | 7,016 Cancelled + 1,837 RTO | Conditional — left as-is |
| `cancel_reason` blanks | 0 Cancelled orders missing reason | Conditional — OK |
| `review_rating` blanks (115,212) | Spread across all statuses | No review given — OK |
| `sale_event` blanks (129,416) | Outside festival windows | No sale event — OK |
| RTO orders (1,837) | ₹72,01,054 item_total, `is_returned=False` | Excluded from revenue analysis |

## Key Findings

1. **Fashion drives returns.** Fashion - Women (26.89%), Fashion - Men (24.00%),
   and Footwear (22.84%) are the three highest-return categories — roughly 2.5x
   the next tier (Electronics Accessories, 10.88%). Grocery shows 0.00%, which
   is a dataset artifact (grocery is typically non-returnable), not a real signal.

2. **COD is the single biggest return-rate driver by payment method.**
   Cash on Delivery returns at 16.95% vs 11.17%–12.41% for every other method
   (UPI 12.39%, Debit Card 12.41%, Credit Card 12.12%, Wallet 11.73%,
   Pay Later 11.47%, EMI 11.17%). COD accounts for 35,857 items — a large
   enough base that this is not noise.

3. **Late delivery roughly doubles return probability.**
   Late-delivered orders return at 18.23% vs 11.68% for on-time deliveries —
   a 6.5 percentage point gap (39,470 late items vs 116,834 on-time items).

4. **Tier 3 cities return more.**
   Tier 3 return rate is 16.80% vs 12.92% (Tier 2) and 12.66% (Tier 1).
   Combined with the COD finding, this suggests returns concentrate where
   logistics reach and payment trust are weaker.

5. **Revenue is concentrated in metros.**
   Delhi (₹5.17Cr), Mumbai (₹5.03Cr), and Bengaluru (₹4.94Cr) are the top
   3 cities by revenue, followed by Chennai (₹3.53Cr) and Hyderabad (₹3.37Cr).

## Recommendations

1. **Reduce COD exposure in high-return categories.** Offer prepaid-only
   discounts or a small COD fee for Fashion/Footwear, where COD + high
   category return rate compound.
2. **Fix delivery SLAs first.** Late delivery is associated with a 6.5pp
   higher return rate; improving on-time delivery has a larger addressable
   base (39,470 late items) than any single category fix.
3. **Tier 3 logistics investment.** Tier 3 returns at 16.80% — prioritize
   address verification and courier quality in Tier 3 before scaling spend there.
4. **Category-specific size/fit support.** Fashion Women/Men and Footwear
   returns are likely size-related; add size guides, fit reviews, or
   free-exchange policies for these categories.

## Dashboard Preview
![Dashboard](dashboard_screenshot.png)
