# Coffee Shop Sales Analysis

An interactive **Microsoft Excel dashboard** analysing six months (January to June) of transaction data
from a coffee chain with three stores in New York. The data was cleaned and shaped with **Power Query**
and summarised with pivot tables, pivot charts and slicers.

![Coffee Shop Sales dashboard](dashboard.png)

## Objective

Analyse retail sales data to find actionable insights that improve the coffee shop's performance.

**Questions answered:**
- How do sales vary by day of the week and hour of the day? When are the peak times?
- What is the total revenue each month?
- How do sales compare across store locations?
- What is the average bill and order size per customer?
- Which products sell best by quantity and revenue?
- How do sales split across product categories and sizes?

## Key insights

| Metric | Value |
|---|---|
| Total sales | **$698,812.33** |
| Total footfall (transactions) | **149,116** |
| Average bill per person | **$4.69** |
| Average items per order | **1.44** |

- **Mornings drive the business.** Orders climb sharply from 7 AM and peak between **8 and 10 AM**,
  then drop by half after 11 AM and stay flat until closing.
- **Coffee and tea make up about two-thirds of revenue.** Coffee brings in 39% and tea 28%,
  followed by bakery at 12% and drinking chocolate at 10%.
- **The three stores perform almost equally.** Hell's Kitchen made $236.5K, Astoria $232.2K and
  Lower Manhattan $230.1K, with similar footfall at each.
- **Top products by revenue:** Barista Espresso ($91.4K), Brewed Chai Tea ($77.1K),
  Hot Chocolate ($72.4K), Gourmet Brewed Coffee ($70.0K) and Brewed Black Tea ($47.9K).
- **Sales are steady across the week.** Every weekday is close to $100K, with no slow day.
- **Sizes:** Regular (31%) and Large (30%) lead and Small is only 9%. 30% of orders have no size
  recorded, which is a data-quality gap worth fixing.

### Recommendations
- Add staff and stock for the **8–10 AM rush**. Run afternoon offers to lift the flat 11 AM–6 PM period.
- Bundle bakery items with the top coffee and tea drinks to raise the $4.69 average bill.
- Record cup size on every order so size-based pricing can be analysed properly.

## Files

| File | Contents |
|---|---|
| `coffee-shop-sales-dashboard.xlsx` | Cleaned data, pivot tables and the interactive dashboard (month and day slicers) |
| `raw-data-coffee-shop-sales.zip` | Original raw transaction dataset |
| `project-report.pdf` | Full project report |
| `analysis-questions.pdf` | Project objective and the questions analysed |
| `dashboard.png` | Dashboard screenshot |

## Tools

Microsoft Excel · Power Query · Pivot Tables / Pivot Charts · Slicers
