# E-commerce Conversion Funnel Analysis

**Syntecxhub Data Analysis Internship · Week 3** · Maryam T Abu

I followed **10,000 online shopping sessions** through four steps (Browse, Add to Cart, Checkout and Purchase) to find where shoppers drop off, which step is the bottleneck, and what the shop should fix first.

**Tools:** SQL Server (cleaning, funnel metrics, session view) · Power BI (dashboard)
**Data:** 21,663 events from 10,000 sessions, 1–31 October 2025, provided by Syntecxhub. Each row is one step a shopper took, with device, region, channel, product category and revenue.

---

## Dashboard

![Overview](screenshots/page1_overview.png)
![Segments](screenshots/page2_segments.png)
![Findings](screenshots/page3_findings.png)

---

## The funnel

| Step | Shoppers | Conversion from previous step | Drop-off | Shoppers lost |
|---|---|---|---|---|
| Browse | 10,000 | | | |
| Add to Cart | 7,059 | 70.6% | 29.4% | 2,941 |
| Checkout | 3,524 | 49.9% | 50.1% | 3,535 |
| Purchase | 1,080 | 30.6% | **69.4%** | 2,444 |

**Overall conversion:** 10.8% · **Revenue:** $1,176,405.78 · **Average order:** $1,089.26 · **Cart abandonment:** 84.7%

## Key findings

1. **Checkout is the bottleneck.** 69.4% of shoppers who reach checkout don't buy. This is the worst step in the funnel.
2. **Cart to checkout loses the most people.** 3,535 shoppers (50.1%) leave with items in their cart.
3. **29.4% only browse** and leave without adding anything to their cart.
4. **About $2.66M of orders were left at checkout,** counting the 2,444 abandoned checkouts at the average order value.
5. **The problem is the checkout process, not one group of shoppers.** Every device (10.4–11.2%) and channel (10.2–11.2%) converts about the same, and a chi-square test showed the differences are within chance.
6. **Electronics earns the most** ($256K), then Fashion ($245K), Home ($230K), Sports ($228K) and Beauty ($218K).
7. **Monday converts best** (12.0%). Tuesday and Wednesday are weakest (9.5–9.6%).
8. **Each 1-point rise in checkout conversion is worth about $38,400 a month.**

## Recommendations

| # | Action | Why |
|---|---|---|
| 1 | **Find the cause first.** Add a one-question exit survey on the checkout page, and log every failed payment by bank, card type and error. | The data shows *where* shoppers leave, not *why*. |
| 2 | **Fix checkout.** Allow guest checkout, cut form fields, save addresses, show the delivery fee and total early, and offer card, transfer and wallet payments with a "retry" button. | Checkout loses 69.4%, the biggest leak. |
| 3 | **Win back abandoned checkouts.** Send an email or SMS linking back to the cart after 1 hour and again after 24 hours. | 2,444 shoppers were one step from buying. |
| 4 | **Move carts to checkout.** Show the delivery cost, stock and return policy on the cart page, and add a free-delivery threshold. | 3,535 shoppers leave at this step. |
| 5 | **Turn browsers into buyers.** Improve search, product photos and reviews, and retarget visitors who left. | 29.4% leave after browsing. |
| 6 | **Fix tracking.** Correct the bounce flag and the session fields before the next analysis. | See the data quality notes below. |
| 7 | **Test before rollout.** A/B test each change. | Raising checkout conversion from 30.6% to 35% would add about **$169K a month**. |

**Success measure:** checkout-to-purchase conversion and overall conversion, tracked weekly.

---

## How I did it

### 1. SQL Server ([`sql/`](sql))

I imported the CSV into a `FunnelAnalysis` database (table `funnel_analysis_data`) using Import Flat File.

| File | What it does |
|---|---|
| `01_funnel_overview.sql` | Counts sessions at each step, with conversion and drop-off rates |
| `02_session_view.sql` | Creates `funnel_sessions`, one row per session: device, region, channel and category from the Browse step, the category bought, flags for each step reached, and revenue. Power BI reads from this view |
| `03_conversion_by_group.sql` | Step conversion by device and by channel |
| `04_bounce_and_value.sql` | Real bounce rate, average order value, and the revenue from a 1-point rise at checkout |
| `05_day_of_week.sql` | Conversion by the day the session started |
| `06_abandonment.sql` | Cart abandonment and the value of orders left at checkout |
| `07_category_revenue.sql` | Orders, revenue and average order value by the category actually bought |
| `08_daily_trend.sql` | Shoppers, purchases, conversion and revenue for each day |

### 2. Power BI

Three pages, with Device and Channel slicers:
- **Overview:** KPI cards, funnel, drop-off rate, shoppers lost at each step, and daily conversion
- **Segments:** conversion by device, channel and weekday, revenue by category, and step conversion by device
- **Findings:** key findings, recommendations, data notes and method

I wrote DAX measures for shoppers, carts, checkouts, purchases, revenue, step conversion, drop-off, shoppers lost, cart abandonment and average order value. Notes for each chart are in the (i) tooltips.

---

## Data quality notes

- **No blanks or duplicates**, and the steps are always in the right order. Each step comes 2 to 5 minutes after the last.
- **Device, channel, region and category change mid-session in about 60% of sessions.** A shopper can't really switch device between steps, so I took these fields from each session's **Browse** step.
- **Revenue by category uses the category bought** (the Purchase step), not the category browsed. Using the Browse category would have wrongly made Beauty the top earner.
- **Bounce_Flag is unreliable.** It said "Yes" for 5,979 sessions that went on to add to cart. I measured bounce as sessions that only browsed (29.4%).
- **1 October and 31 October are partial days,** because the data starts and ends at about 7:30pm.

## Limitations

- This is generated sample data, so the project shows the method, not a real shop's results.
- The data shows *where* shoppers leave, not *why*. The recommendations start with finding the cause for that reason.
- One month of data is too short to show seasonal patterns. The weekday differences may be chance.

## About

Built by Maryam Tolulope Abubakar. [LinkedIn](https://www.linkedin.com/in/maryam-abu-analyst) · [GitHub](https://github.com/MaryamTAbu-prog)
