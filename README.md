# Do Late Deliveries Lead to Lower Reviews?

**One broken delivery promise, and a 4.29-star experience starts looking like 2.27.**

I analyzed online orders from Olist, a Brazilian e-commerce platform, to see what happens to reviews when packages arrive late.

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
| 4. Summary (Excel) | Built a pivot table and formulas | Many teams work in spreadsheets, so they can check the numbers themselves |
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

Delays can happen. Leaving people guessing doesn't have to. Late orders were a small share, but their reviews were far lower, so realistic dates and honest updates are a good place to start.

## Limitations

- This shows that late delivery and low reviews **go together**. It does not prove that delay is the only cause. Damaged items or seller issues could also play a part.
- Review comparisons only include orders that have a review (95,830). Among these, the late rate is 6.7%. There were 646 delivered orders without a review.
- Orders without a delivery date were not included.
- If an order had more than one review, I averaged the scores.
- The data is historical (2016 to 2018), so it may not reflect current performance.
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