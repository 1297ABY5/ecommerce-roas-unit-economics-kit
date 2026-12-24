# E-Commerce Unit Economics & Break-Even ROAS Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for](https://img.shields.io/badge/for-DTC%20%7C%20e--commerce%20operators-blue.svg)](#who-this-is-for)

Free, open-source CSV templates and Markdown checklists for **global DTC and e-commerce operators** who want to know what each product really earns per order, how much they can afford to pay to acquire a customer, and whether paid advertising is actually profitable.

No sign-up, no email gate, no region-specific assumptions. Works with any store platform, ad channel or fulfilment setup. The CSV example columns are labelled USD only to make the sample data clear; use your own currency, but keep one currency throughout.

## Contents

- [Who this is for](#who-this-is-for)
- [What's included](#whats-included)
- [Quick start](#quick-start)
- [The profitability workflow](#the-profitability-workflow)
- [Key formulas](#key-formulas)
- [How to use these well](#how-to-use-these-well)
- [Contributing](#contributing)
- [License](#license)

## Who this is for

- DTC and e-commerce founders who run their own ads
- Growth, performance marketing and finance leads reviewing ad spend
- Small online brands preparing pricing, discount or product decisions

## What's included

| File | Use it when… | Time to complete |
|---|---|---|
| [`templates/landed-cost-breakdown-starter.csv`](templates/landed-cost-breakdown-starter.csv) | You need the true cost of each unit delivered to your warehouse: factory cost, freight, duties, insurance, brokerage and receiving | 30–60 min |
| [`templates/sku-unit-economics-and-breakeven-roas.csv`](templates/sku-unit-economics-and-breakeven-roas.csv) | You want contribution margin, break-even ROAS and a target CPA for each SKU | 30–60 min |
| [`checklists/break-even-roas-and-margin-audit.md`](checklists/break-even-roas-and-margin-audit.md) | You want to audit margins, break-even ROAS, MER, refund drag and discount-code erosion | 45–60 min |
| [`checklists/ad-account-profitability-review.md`](checklists/ad-account-profitability-review.md) | Weekly and monthly reviews of paid acquisition across channels | 30–45 min per review |

All rows in the CSV templates are **example data** and are labelled as such. Replace them with your own numbers.

## Quick start

```bash
git clone https://github.com/1297ABY5/ecommerce-roas-unit-economics-kit.git
cd ecommerce-roas-unit-economics-kit
```

Or open any file above and click **Raw** to copy it. The CSVs open in Excel, Google Sheets, LibreOffice or Numbers.

1. **Work out landed cost** per SKU with the [landed cost breakdown starter](templates/landed-cost-breakdown-starter.csv). Use the total landed cost as the Product COGS input in the next step.
2. **Calculate unit economics** per SKU with the [SKU unit economics and break-even ROAS template](templates/sku-unit-economics-and-breakeven-roas.csv).
3. **Audit** your margins and ad targets with the [break-even ROAS and margin audit](checklists/break-even-roas-and-margin-audit.md).
4. **Review ads regularly** with the [ad account profitability review](checklists/ad-account-profitability-review.md).
5. Replace every placeholder in `[square brackets]` with real details and delete any section that doesn't apply.

## The profitability workflow

```
 Supplier & freight invoices ──► Landed cost per SKU ──► SKU contribution margin ──► Break-even ROAS & target CPA ──► Margin audit ──► Weekly / monthly ad review
```

## Key formulas

| Metric | Formula |
|---|---|
| Total landed cost per unit | Factory unit cost + inbound freight + customs duty & tariff + insurance & brokerage + warehouse receiving (all per unit) |
| Total batch outlay | Total landed cost per unit × MOQ |
| Net revenue | Retail price × (1 − discount %) |
| Contribution margin | Net revenue − product COGS − shipping & packaging − payment processing fee − return allowance |
| Contribution margin % | Contribution margin ÷ net revenue |
| Break-even ROAS | Net revenue ÷ contribution margin (= 1 ÷ contribution margin %) |
| Break-even CPA | Contribution margin (the most you can spend on ads per order before that order loses money) |
| Target CPA | Break-even CPA × your chosen profit buffer (the example rows use 70%, i.e. leaving 30% of contribution margin as profit; choose your own) |
| MER (Marketing Efficiency Ratio) | Total revenue ÷ total marketing spend, across all channels |

Notes on the example data:

- Payment processing fees in the examples are illustrative; use the fees your payment provider actually charges.
- Taxes collected from customers and paid to authorities (such as sales tax or VAT) are excluded from net revenue. Treatment depends on where you sell, so check locally.
- Fixed overheads (salaries, software, rent) are not included in contribution margin.

Definitions vary between platforms and teams, especially for ROAS and revenue (gross vs. net, with or without shipping and taxes). Write down the definitions you use and apply them consistently.

## How to use these well

- **Use landed cost, not factory cost.** Freight, duties and fees are real product costs.
- **Compare platform ROAS with blended MER.** Each ad platform reports conversions its own way; MER looks at the whole business.
- **Watch discounts.** A discount code reduces net revenue but usually not your costs, so margin falls faster than the discount percentage.
- **Account for returns.** Returns cost money even when the product comes back.
- **Review regularly.** Costs, fees, ad performance and product mix change over time.

## Contributing

Contributions from anywhere in the world are welcome: better wording, translations, formula corrections, or new templates. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Rustic Ridge. Use, adapt and share freely, including commercially. Templates are not financial, accounting, tax or investment advice.

---

<sub>

**Want the full Excel/PDF toolkit?** These starters cover the essentials. From [Rustic Ridge](https://rusticridge.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=ecommerce-roas-unit-economics-kit): the paid [E-Commerce Unit Economics, ROAS & Margin Control Kit](https://rusticridge.gumroad.com/l/ecommerce-margin-roas-kit/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=ecommerce-roas-unit-economics-kit), also available on [Payhip](https://payhip.com/b/gNwk2?utm_source=github&utm_medium=readme&utm_campaign=ecommerce-roas-unit-economics-kit). Use code `LAUNCH25` for 25% off. Want all 10 toolkits? Get the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=ecommerce-roas-unit-economics-kit).

</sub>
