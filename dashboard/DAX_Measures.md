# DAX measures and KPI logic

**Uchechukwu Sharon Okwu | Documentation & Quality Lead | MGMT-6219**

This reference explains the team's KPI calculations from the final report (Appendix D) and the supplied dashboard template. The DAX examples are reconstructed, not exported from or tested in the original Power BI model. Table and column names follow the supplied technical reference; verify them before reuse. My contribution was documentation and quality review, not sole authorship of the dashboard or measures.

## 1. Sales overview

```dax
Total Sales 2026 = SUM('Sales'[Total sales])
Total Sales 2025 = SUM('Sales'[Total sales (previous_year)])
Total Orders 2026 = SUM('Sales'[Orders])
Total Orders 2025 = SUM('Sales'[Orders (previous_year)])
AOV 2026 = DIVIDE([Total Sales 2026], [Total Orders 2026])
AOV 2025 = DIVIDE([Total Sales 2025], [Total Orders 2025])
```

Average order value (AOV) uses reported sales including applicable taxes and charges divided by orders. This avoids averaging monthly averages.

```dax
Sales YoY Growth = DIVIDE([Total Sales 2026] - [Total Sales 2025], [Total Sales 2025])
Orders YoY Growth = DIVIDE([Total Orders 2026] - [Total Orders 2025], [Total Orders 2025])
AOV YoY Growth = DIVIDE([AOV 2026] - [AOV 2025], [AOV 2025])
```

Format growth as percentages. Month filters should apply consistently to both periods. DIVIDE returns blank by default when its denominator is zero.

## 2. Product and market performance

```dax
Canada Sales Share =
DIVIDE(
    CALCULATE(SUM('Markets'[Total sales]), 'Markets'[Billing country] = "Canada"),
    CALCULATE(SUM('Markets'[Total sales]), REMOVEFILTERS('Markets'[Billing country]))
)
Canada Sales Share 2025 =
DIVIDE(
    CALCULATE(SUM('Markets'[Total sales (previous_year)]), 'Markets'[Billing country] = "Canada"),
    CALCULATE(SUM('Markets'[Total sales (previous_year)]), REMOVEFILTERS('Markets'[Billing country]))
)
Product Sales = SUM('Products'[Total sales])
Net Quantity Sold = SUM('Products'[Net items sold])
```

Country share compares Canadian sales against all billing countries. Product sales and net quantity can support Top N visual filters. Product totals should not be substituted for monthly sales totals because the reports do not fully reconcile.

## 3. Website and conversion performance

```dax
Completed Checkouts 2026 = SUM('Website'[Sessions that completed checkout])
Total Sessions 2026 = SUM('Website'[Sessions])
Conversion Rate 2026 = DIVIDE([Completed Checkouts 2026], [Total Sessions 2026])
Conversion Rate 2025 =
DIVIDE(
    SUM('Website'[Sessions that completed checkout (previous_year)]),
    SUM('Website'[Sessions (previous_year)])
)
```

The overall conversion rate uses all sessions as the denominator, rather than averaging monthly rates. Display with sufficient decimal places. Completed checkout sessions and orders are distinct measures.

## 4. Shopping journey

| Stage | Retention calculation |
|---|---|
| Total sessions | 100% when sessions exist |
| Cart additions | Cart addition sessions / total sessions |
| Reached checkout | Reached checkout sessions / cart addition sessions |
| Completed checkout | Completed checkout sessions / reached checkout sessions |

The funnel uses aggregated session counts, not individual customer tracking. Stage retention measures progression from the preceding stage; overall conversion uses total sessions. The original funnel expressions were not extracted.

## 5. Quality and confidentiality

Check reporting periods, denominators, missing values, aggregation levels and percentage formatting before interpreting the KPIs. Investigate unusual traffic rather than assuming its cause. The examples contain no original source records or financial results. The accompanying original screenshots contain sensitive business information and require permission before sharing.

Source: Team 5 final project report, Sections 2–3 and Appendix D; supplied team dashboard technical reference.
