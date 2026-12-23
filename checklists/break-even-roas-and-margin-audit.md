# Break-Even ROAS and Margin Audit

> Goal: confirm that each product's contribution margin is calculated correctly, set honest break-even and target ROAS/CPA figures, and find margin leaking through refunds, discounts, shipping and fees.

**Store / brand:** [Name] · **Period reviewed:** [YYYY-MM-DD to YYYY-MM-DD] · **Currency:** [Currency] · **Reviewed by:** [Name] · **Date:** [YYYY-MM-DD]

Use this together with the [SKU unit economics and break-even ROAS template](../templates/sku-unit-economics-and-breakeven-roas.csv) and the [landed cost breakdown starter](../templates/landed-cost-breakdown-starter.csv).

---

## Key formulas

| Metric | Formula | What it tells you |
|---|---|---|
| Net revenue per order (or unit) | Retail price × (1 − discount %) + shipping charged to customer (if any) | What you actually keep in revenue before costs |
| Contribution margin | Net revenue − product COGS (landed) − shipping & packaging − payment processing − return allowance − other variable costs | Money left from an order to pay for marketing and overheads |
| Contribution margin % | Contribution margin ÷ net revenue | Share of each revenue unit available for acquisition and profit |
| Break-even ROAS | Net revenue ÷ contribution margin = 1 ÷ contribution margin % | The ROAS at which ad spend equals contribution margin |
| Break-even CPA | Contribution margin per order | Maximum ad cost per order before it loses money |
| Target CPA | Break-even CPA × (1 − desired profit share) | Ad cost per order that leaves your chosen profit |
| Target ROAS | Net revenue ÷ target CPA | ROAS needed to hit the target CPA |
| MER (Marketing Efficiency Ratio) | Total revenue ÷ total marketing spend | Blended efficiency across all channels and organic sales |
| Break-even MER | 1 ÷ contribution margin % (same basis as break-even ROAS, applied to total spend and total revenue) | Blended level below which marketing spend exceeds contribution |
| Refund drag | Refunded revenue ÷ gross revenue | How much revenue is lost to refunds |
| Discount rate | Discounts given ÷ gross revenue before discounts | How much revenue is given away through discounts |

Be consistent about whether revenue includes shipping charges and excludes taxes. Write your definitions here:

- **Revenue definition used:** [e.g. product revenue after discounts, excluding taxes, excluding shipping charged]
- **Costs treated as variable:** [list]

---

## 1. Landed cost check

- [ ] Product COGS uses **landed cost** (factory cost + inbound freight + duties & tariffs + insurance & brokerage + warehouse receiving), not just the factory price.
- [ ] Freight and duty invoices are allocated per unit on a clear basis (e.g. by units, weight, volume or value).
- [ ] Currency conversions use a recorded exchange rate and date.
- [ ] Costs from the latest purchase orders are used, or older costs are flagged.
- [ ] Packaging that ships with the product is included either in COGS or in shipping & packaging, once.

## 2. Contribution margin check

- [ ] Net revenue reflects the **actual selling price after discounts**, not the list price.
- [ ] Shipping cost is the **average cost you pay** per order for this SKU (including any free-shipping offers), not the amount charged to the customer.
- [ ] Payment processing includes percentage and fixed fees, allocated per order.
- [ ] Marketplace, platform or transaction fees are included if you sell through marketplaces.
- [ ] Fulfilment / pick-and-pack fees are included if a third party fulfils orders.
- [ ] A **return allowance** is included, based on your own return and refund data for this SKU.
- [ ] Contribution margin and contribution margin % are recalculated and spot-checked for each SKU.
- [ ] Any SKU with negative or very low contribution margin is flagged.

## 3. Break-even ROAS and CPA

- [ ] Break-even ROAS is calculated for each SKU (or for a typical order mix).
- [ ] Break-even CPA is set equal to contribution margin per order.
- [ ] A **target CPA / target ROAS** is set with an explicit profit share.
- [ ] For orders with multiple items, break-even figures are based on **order-level** contribution, not a single SKU.
- [ ] Targets for new-customer acquisition and repeat purchases are considered separately if their margins differ.
- [ ] Targets are shared with whoever manages ads, with the definitions used.

| SKU | Contribution margin | Contribution margin % | Break-even ROAS | Break-even CPA | Target CPA | Target ROAS |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

## 4. MER check

- [ ] Total revenue and **total marketing spend** (all paid channels, agencies, creators, affiliates) are collected for the same period.
- [ ] MER is calculated and compared with break-even MER.
- [ ] Platform-reported ROAS is compared with MER; large gaps are investigated (attribution windows, view-through conversions, double counting).
- [ ] MER is tracked over time, not just for one period.

## 5. Refund and return drag

- [ ] Refund rate and refunded revenue are measured per SKU and overall.
- [ ] Costs that are **not recovered** on returns are identified (outbound shipping, return shipping, payment fees, damaged or unsellable stock).
- [ ] Return reasons are reviewed for product, sizing, description or quality issues.
- [ ] The return allowance in the unit economics template matches actual data.

## 6. Discount-code margin erosion

- [ ] Discount usage is measured: share of orders with a code, and average discount.
- [ ] Contribution margin is recalculated **with and without** the most-used discounts.
- [ ] Stacked discounts, free-shipping thresholds and bundle offers are checked for combined impact.
- [ ] Codes leaked to coupon sites or reused beyond their intent are identified.
- [ ] Break-even ROAS is updated for discounted orders, since lower margin means a higher break-even ROAS.

### Discount impact example (illustrative numbers, based on example SKU-004)

| | No discount | 15% discount |
|---|---|---|
| Retail price | 24.00 | 24.00 |
| Net revenue | 24.00 | 20.40 |
| Variable costs (COGS, shipping, fees, returns) | 11.16 | 11.16 |
| Contribution margin | 12.84 | 9.24 |
| Break-even ROAS | 1.87 | 2.21 |

The variable costs are kept the same in both columns for illustration; in practice some fees change with the order value. Replace with your own figures.

## 7. Actions

| # | Finding | SKU / area | Action | Owner | Due date | Done? |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |

---

Related: [Ad account profitability review](ad-account-profitability-review.md)
