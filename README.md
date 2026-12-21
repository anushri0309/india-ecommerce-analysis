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
1. [Fill in: return rate by category — which category is highest?]
2. [Fill in: COD vs Prepaid return rate]
3. [Fill in: late delivery vs return rate]
4. [Fill in: revenue by city tier]

## Recommendations
1. [Based on finding 1]
2. [Based on finding 2]
3. [Based on finding 3]

## Limitations
- Synthetic dataset
- No cost data → no profit calculation
- RTO excluded from revenue; stated explicitly
