# One busy February: which product should we back?

A product investment analysis for a simulated cycling clothing brand, Squiddle (iO-Sphere data analytics programme). All figures are aggregated: no row-level sales or listing data is shared.

![Monthly profit, same 7 months](images/monthly_profit.png)

## The question
A recommendation said: put everything into men's bib shorts, because profit grew 68.6%. Is that the right product to back?

## Data
- **Squiddle sales:** 21,145 order rows across the whole range, Mar 2021 to Feb 2023; this analysis covers its three clothing lines. Profit = (price − cost) × quantity.
- **eBay UK:** 789 bib shorts listings, 15 Dec 2026; 265 new men's bib shorts used as the price benchmark.

## Findings
1. **The 68.6% is real, but it compares the wrong months.** It runs from August (quiet) to February (peak season). All three products peak in January, and 53% to 56% of each product's profit falls in December to February.
2. **The growth figure depends on the start month.** Start in September instead and tights grow 74.1%, ahead of bib shorts at 64.4%.
3. **Compared fairly, tights earn the most.** Over the same 7 months (Aug 2022 to Feb 2023): women's tights £1.61m profit a month, men's bib shorts £1.40m, men's sports shorts £0.79m.
4. **Price is a separate question.** Our bib shorts cost £89.99: 2.6 times the eBay UK median asking price (£33.98) and 1.5 times the premium-brand median (£61.00).
5. **The quantities need checking.** All 487 tights rows and 82 of 365 bib shorts rows have quantities that aren't whole numbers (for example 1,054.995 tights). You can't sell part of a pair.

## Recommendation
Don't go all in on one product yet. A sequence instead:
1. Ask the data owner why quantities have decimals.
2. Pilot women's tights.
3. Test the bib shorts price before changing it.

## Limits
- Sales data ends in February 2023, so it can't show what sells today.
- eBay prices are what sellers asked on one day, not what buyers paid.
- Tights and bib shorts have only 7 months of data, so there is no full year to compare.

## How I worked it out (Excel and Power BI)
**Profit per row (Sales_Work sheet)**
```
Month:   =TEXT(I2,"yyyy-mm")
Profit:  =(H2-G2)*J2        price − cost, × quantity
```
**Profit per month:** a PivotTable with Rows = product, Columns = month, Values = Sum of profit, then the 7-month average:
```
=SUM(G5:M5)/7
```
**Growth checks**
```
First vs last month:    =(C4-B4)/B4*100                              → 68.6% bib shorts
First 3 vs last 3:      =(AVERAGE(E15:G15)-AVERAGE(B15:D15))/AVERAGE(B15:D15)*100
Dec–Feb share:          =SUM(B8:B10)/SUM(B4:B10)*100
```
**Price benchmark**
```
Listings used:   =COUNTIF(P2:P1000,"Yes")   → 265
Times higher:    =89.99/B11                  → 2.65
```
**Dashboard:** Power BI, built from the raw sales file so the profit figures could be checked against Excel independently.

Full cleaning steps: [`method/cleaning_log.md`](method/cleaning_log.md)

## Tools
Excel (Power Query, PivotTables), Power BI

## Files
- `images/monthly_profit.png`: monthly profit chart
- `data/profit_by_month.csv`: monthly profit totals per product
- `data/summary.csv`: profit per month, growth checks, decimal counts
- `data/price_benchmark.csv`: eBay UK benchmark figures
- `method/cleaning_log.md`: every cleaning step with row counts
