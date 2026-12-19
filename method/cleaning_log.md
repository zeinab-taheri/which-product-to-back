# Cleaning log

## Sales data (squiddle_sales.csv, 21,145 rows, 10 columns)
| Step | What | Why |
|---|---|---|
| Import | Loaded the CSV with Power Query | Repeatable: the file can be refreshed |
| Month | `=TEXT(OrderDateKey,"yyyy-mm")` | To group profit by month |
| Profit | `=(ProductPrice-ProductCost)*Quantity` | Profit per row |
| Same window | Compared Aug 2022 to Feb 2023 only | Tights and bib shorts were on sale for 7 months; sports shorts for 12 |
| Decimal check | Counted rows where Quantity is not a whole number | You can't sell part of a pair |

Note: my first import rounded Quantity to whole numbers. I fixed the source query, and the totals here are checked against the raw file with decimals kept: profit per month moves by less than £100 (tights £1,606,757 rounded vs £1,606,821 kept), so the ranking does not change.

## eBay UK benchmark (15 Dec 2026)
| Step | What | Rows before | Rows after |
|---|---|---|---|
| Source | eBay UK bib shorts file, cleaned and in pounds | 789 | 789 |
| Filter | Kept `in_benchmark = Yes` (new men's bib shorts) | 789 | 265 |
| Median | Median asking price of the 265 | 265 | £33.98 |

## First eBay file (US site, 22 May 2025), replaced on 16 Dec
| Step | What | Rows before | Rows after |
|---|---|---|---|
| Duplicates | Removed on item_id (extracted from the URL) | 457 | 435 |
| Not shorts | Kept titles containing "short" | 435 | 430 |
| Short sleeve | Removed titles containing "sleeve" | 430 | 428 |
| Currency | price_gbp = price x 0.74516 (ECB rate, 22 May 2025) | 428 | 428 |
| Flags | is_cycling (16 Yes), condition_group (404 New, 24 Pre-owned), is_outlier (14 Yes) | 428 | 428 |

Replaced because it held only 16 bike shorts, mostly fashion shorts rather than padded cycling bib shorts, priced in dollars.
