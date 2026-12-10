# Coffee Shop Sales Analysis

[![Notebook](https://github.com/Ashutosh-Gupta84/Coffee-Shop-Sales-Analysis/actions/workflows/notebook.yml/badge.svg)](https://github.com/Ashutosh-Gupta84/Coffee-Shop-Sales-Analysis/actions/workflows/notebook.yml)

An interactive **Microsoft Excel dashboard** analysing six months (January to June) of transaction data
from a coffee chain with three stores in New York. The data was cleaned and shaped with **Power Query**
and summarised with pivot tables, pivot charts and slicers.
The same analysis is also done in **Python** (pandas and matplotlib) in a Jupyter notebook. See below.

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
- **Strong growth:** revenue drops slightly in February, then rises every month, reaching $166K in June, 2.2× February.
- **Sizes:** Regular (31%) and Large (30%) lead and Small is only 9%. The 30% with no size are
  bakery, syrups, beans, merchandise and espresso shots, which are not sold in cup sizes.

### Recommendations
- Add staff and stock for the **8–10 AM rush**. Run afternoon offers to lift the flat 11 AM–6 PM period.
- Bundle bakery items with the top coffee and tea drinks to raise the $4.69 average bill.
- Promote Small sizes (only 9% of orders) or drop them to simplify the menu.

## Python version of the analysis

[`coffee-shop-analysis.ipynb`](coffee-shop-analysis.ipynb) reads the raw data straight from the zip file. It recomputes every dashboard figure with **pandas** and adds views the Excel dashboard doesn't have: month-on-month growth, revenue by store over time, and an hour × day heatmap.

![Transactions by day and hour](images/heatmap-day-hour.png)

The heatmap shows that 8 to 10 AM is the rush on every day of the week, weekends included. 10 AM is the busiest hour every day.

Run it yourself:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook coffee-shop-analysis.ipynb
```

## Files

| File | Contents |
|---|---|
| `coffee-shop-sales-dashboard.xlsx` | Cleaned data, pivot tables and the interactive dashboard (month and day slicers) |
| `raw-data-coffee-shop-sales.zip` | Original raw transaction dataset |
| `project-report.pdf` | Full project report |
| `analysis-questions.pdf` | Project objective and the questions analysed |
| `coffee-shop-analysis.ipynb` | The same analysis in Python (pandas, matplotlib) |
| `dashboard.png` | Dashboard screenshot |

## Tools

Microsoft Excel · Power Query · Pivot Tables / Pivot Charts · Slicers · Python · pandas · matplotlib · Jupyter

## License

[MIT](LICENSE)
