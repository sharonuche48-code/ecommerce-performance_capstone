# KPI Calculations and Business Interpretation

**E-Commerce Analytics & Business Performance Assessment**  
Uchechukwu Sharon Okwu | Documentation & Quality Lead  
Fanshawe College | MGMT-6219 | Riipen

## Purpose

This guide documents how our team measured e-commerce performance. My role involved reviewing the consistency of findings and helping explain what the measures mean for business decisions. The [DAX reference](../dashboard/DAX_Measures.md) provides companion illustrative implementation logic; this guide describes the team's documented calculation definitions, not a claim that I authored the original measures.

## Core dashboard KPIs

| KPI | Calculation | Business interpretation |
| --- | --- | --- |
| Total sales | Sum of reported total sales | Tracks reported sales, including applicable taxes and charges; not profit. |
| Total orders | Sum of reported orders | Indicates purchasing activity in the reporting period. |
| Average order value (AOV) | Total sales / total orders | Shows the average reported sales value per order. |
| Canada sales share | Canadian sales / total billing-country sales × 100 | Indicates the concentration of sales in the Canadian market. |
| Completed checkouts | Sum of sessions completing checkout | Counts completed checkout sessions, which are not necessarily equal to orders. |
| Website conversion rate | Completed checkout sessions / total sessions × 100 | Measures the proportion of recorded sessions ending in completed checkout. |

## Supporting calculations

| Measure | Calculation | Business interpretation |
| --- | --- | --- |
| Year-over-year growth | (Current value − prior value) / prior value × 100 | Compares sales, orders or AOV over equivalent periods. |
| Product sales contribution | Selected product sales / total sales in product report × 100 | Identifies how much a product or group contributes to reported product sales. |
| Net quantity sold | Sum of reported net items sold | Helps compare purchasing volumes across products or categories. |
| Cart addition rate | Sessions with cart additions / total sessions × 100 | Indicates recorded cart activity relative to traffic. |
| Cart-to-checkout rate | Sessions reaching checkout / sessions with cart additions × 100 | Compares checkout-stage activity with cart-stage activity. |
| Checkout completion rate | Completed checkout sessions / sessions reaching checkout × 100 | Compares completed checkout activity with checkout-stage activity. |
| Stage drop-off rate | 100% − stage progression rate | Highlights declines between recorded stages. |

## Quality assurance and interpretation

- Compare January–October 2026 with the corresponding months in 2025.
- Calculate period AOV and conversion using totals, not unweighted averages of monthly ratios.
- Treat division by zero as undefined; do not invent a percentage when the denominator is zero.
- Use the product report as the denominator for product contribution because its totals differ from the monthly sales report.
- Keep sessions and orders distinct. Aggregated journey counts do not identify individual shoppers or prove why they stopped progressing.
- Investigate unusual traffic before treating changes in conversion as evidence of changes in customer behaviour.
- When displaying ratios as percentages in Power BI, use percentage formatting or multiply by 100 for a numeric percentage, not both.

## Related documentation

- [Analytical methodology](Analytical_Methodology.pdf)
- [Dashboard documentation](../dashboard/Dashboard_Documentation.pdf)
- [DAX measures](../dashboard/DAX_Measures.md)

**Privacy note:** This guide includes definitions only. No raw or cleaned client data or actual financial results are included.

**Source:** Team 5 final capstone report, sections 2–3 and Appendix D; shared portfolio KPI template.
