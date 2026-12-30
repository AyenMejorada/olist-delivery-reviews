# Olist Delivery Delays vs Review Scores

**Question:** Do late deliveries get lower review scores?

**Dashboard:** https://public.tableau.com/views/OlistDeliveryDelaysvsReviews/Dashboard1

**Tools:** Python (pandas), SQL (SQLite), Excel, Tableau Public
**Data:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)

## Findings
- 6.8% of delivered orders arrived late (6,535 of 96,476).
- Late orders averaged 2.27 out of 5, vs 4.29 for on-time orders.
- Scores fell to 2.11 at 4-7 days late and 1.70 at 8+ days.

## Suggested next step
Test whether updating customers early about delays helps, ideally before day 4.

## Limitations
- This shows an association, not proof that delays cause low scores.
- Score comparisons include only reviewed orders (95,830), where the late rate is 6.7%.
- Multiple reviews on one order were averaged.