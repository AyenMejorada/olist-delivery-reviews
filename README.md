# Your Package Is Late. How Bad Can It Get?

**For more than 4 in 10 late orders, it meant arriving 8 or more days late. Their average review: 1.70 out of 5.**

A look at online orders from Olist, a Brazilian e-commerce platform (2016 to 2018).

**[Explore the interactive dashboard](https://public.tableau.com/views/OlistDeliveryDelaysvsReviews/Dashboard1)**

![Dashboard showing the late rate, review scores by delay, and order counts by delay](images/dashboard.png)

## The short version

Most orders arrived on time. The late ones got much lower reviews, and the longer the wait, the lower the score.

My take: **don't promise what you can't keep, and if plans change, say so early.**

## The problem

We've all checked that "expected delivery" date and planned around it. To a customer, it's a promise.

So I asked three things:

1. How often do orders arrive late?
2. Do late orders get lower reviews?
3. Does a longer delay mean a worse review?

## Why it matters

Reviews are how customers say whether they were happy, and future buyers often read them before deciding. If late deliveries go together with low reviews, then delivery is not only a logistics concern. It is also a customer experience concern.

This project does not measure lost sales or returning customers, so I do not claim any effect on revenue.

## The data

I used the public [Brazilian E-Commerce Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle. I mainly needed two tables:

- **Orders:** when each order was expected and when it actually arrived
- **Reviews:** the score from 1 to 5 that the customer gave

## What I did, and why I did it

| Step | What I did | Why it matters |
|---|---|---|
| 1. Cleaning (Python) | Converted the dates, set aside orders with no delivery date, and combined orders with reviews | Wrong or messy data leads to wrong answers |
| 2. Analysis (Python) | Labeled each order as on time or late, then grouped late orders by length of delay | This turns thousands of rows into answers to the questions above |
| 3. Checking (SQL) | Ran the same analysis again using database queries | Two methods giving the same result makes a mistake less likely |
| 4. Summary (Excel) | Built PivotTables, lookups (XLOOKUP, VLOOKUP), formulas and data validation | Many teams work in spreadsheets, so they can check the numbers themselves |
| 5. Dashboard (Tableau) | Turned the results into charts | A chart can be understood in seconds, even without a technical background |

An order counts as **late** if it arrived after the expected date. Arriving on the expected date counts as on time.

## What I found

**Finding 1: Most orders arrived on time.**
Out of 96,476 delivered orders, 6,535 were late. That is **6.8%**, or about 7 in every 100.

**Finding 2: Late orders got much lower reviews.**

| Delivery | Average review (out of 5) |
|---|---|
| On time | 4.29 |
| Late | 2.27 |

**Finding 3: The longer the delay, the lower the score.**

| Delay | Orders with a review | Average review |
|---|---|---|
| On time | 89,448 | 4.29 |
| 1 to 3 days late | 1,852 | 3.29 |
| 4 to 7 days late | 1,748 | 2.11 |
| 8 or more days late | 2,782 | 1.70 |

The score is already down by 1 point within the first 3 days, and by more than 2 points at 4 to 7 days.

## A closer look by location (Excel)

### The business question
Late orders got lower reviews. My next question: **do ratings also differ by where buyers live?**

### Why it matters
A team can’t check everything at once. Seeing where ratings are lower helps it decide **where to look first**.

### What I did
1. Took a random sample of 3,000 reviewed orders.
2. Used XLOOKUP to add each buyer’s state and a product ID.
3. Used VLOOKUP to add the product category and its English name.
4. Added a rule that review scores must be from 1 to 5.
5. Built a state dropdown that shows orders, average review and late rate.
6. Used PivotTables to compare delay groups and states.

### What I found

| State | Orders | Average review (out of 5) |
|---|---|---|
| São Paulo (SP) | 1,281 | 4.27 |
| Rio de Janeiro (RJ) | 389 | 3.99 |
| Minas Gerais (MG) | 363 | 4.22 |
| All sampled orders | 3,000 | 4.18 |

- **São Paulo had the most orders**, about 43 in every 100.
- **Rio de Janeiro was second in orders but rated below the overall average.**
- Pernambuco (PE) was lowest among states with at least 50 orders (3.62), but it had only 52.

### What problem this helps with
It turns “reviews could be better” into a narrower question: **what is happening with orders in Rio de Janeiro?** It does not solve the problem yet, but it gives a team a place to start.

### What I’d do next for Rio de Janeiro
1. Compare its late rate with other states, using all orders.
2. Compare on-time and late reviews within the state.
3. Check which product categories are involved.
4. Read the review comments to see what buyers complain about.
5. If delays are a big factor, test clearer delivery dates and earlier delay updates, then compare results.

Workbook: [`olist_lookup_practice.xlsx`](data/cleaned/olist_lookup_practice.xlsx)

## What I'd recommend

I only had the dataset, not the product or the team behind it. So treat these as ideas to test, not proven fixes.

**1. Give dates customers can trust.**
If arriving early isn't realistic, don't set that expectation. I'd rather be given an honest date than a hopeful one. Longer estimates might put off some buyers, so test this too.

**2. Speak up as soon as a delay is likely.**
Don't let customers find out by waiting. Tell them right away, explain why, and give a new date.

**3. Step in before day 4.**
By 4 to 7 days late, the average score is down to 2.11. Flag at-risk orders early.

**4. Take extra care of very late orders.**
Offer direct support, and test whether a voucher or shipping refund helps.

**5. Keep checking.**
Track the late rate and review scores monthly. To test an idea, try it on some orders and compare them with the rest.

## Conclusion

**Your package is late. How bad can it get?**

In this data, bad: orders 8 or more days late averaged just **1.70 out of 5**, compared with **4.29** for on-time orders. And these were not rare cases among late orders. They were 2,782 of the 6,382 late orders with a review.

Delays can happen. Leaving people guessing doesn’t have to. Realistic dates and honest updates are a good place to start, and worth testing.

## Limitations

- This shows that late delivery and low reviews **go together**. It does not prove that delay is the only cause. Damaged items or seller issues could also play a part.
- Review comparisons only include orders that have a review (95,830). Among these, the late rate is 6.7%. There were 646 delivered orders without a review.
- Orders without a delivery date were not included.
- If an order had more than one review, I averaged the scores.
- The data is historical (2016 to 2018), so it may not reflect current performance.
- The location findings come from a 3,000-order sample, not all orders. They do not show why ratings differ.
- For orders with several items, only the first matching product is used.
- I added product categories but have not analyzed them yet.
- I did not yet study why orders were late, such as location, seller, or product type.

## Next steps

- Check which states, sellers, or product categories have the most delays
- Read the written review comments to see what late customers complain about

## Tools used

Python (pandas), SQL (SQLite), Excel, Tableau Public

The code and SQL queries are in [`notebooks/delivery_analysis.ipynb`](notebooks/delivery_analysis.ipynb).

---

**Ayen Mejorada**
[LinkedIn](https://www.linkedin.com/in/ayen-mejorada-0172a53b3/) | [GitHub](https://github.com/AyenMejorada)