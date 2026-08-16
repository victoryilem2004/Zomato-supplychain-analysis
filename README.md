# Zomato Last-Mile Delivery Analysis: Finding the Real Causes of Late Deliveries

## The Business Problem

Zomato, one of India's largest food delivery platforms, delivers thousands of orders every day, but not all of them arrive on time. The challenge isn't just knowing *that* an order was late, it's knowing *why*. Some delays are unavoidable (a festival crowd, a storm, rush-hour traffic). Others are within the company's control (how orders are dispatched, how well vehicles are maintained, which delivery partners consistently underperform).

I set out to answer three questions for Zomato's operations team:

1. How does the actual delivery time compare to what a delivery *should* ideally take, given the conditions?
2. Can I tell the difference between a delay that's expected (bad weather, festival traffic) and one that's an operational failure?
3. What specific, actionable levers can Zomato pull to speed up deliveries and improve reliability?

## Dataset

The analysis used a real-world Zomato delivery dataset covering **45,584 orders**, including delivery partner details (age, rating), pickup and delivery coordinates, weather and traffic conditions, vehicle type and condition, order type, festival flags, city type, and the actual delivery time in minutes.

## Approach, in Plain Terms

Instead of just asking "was this delivery late?", which doesn't account for the fact that a delivery in a storm *should* take longer than one on a clear day, I built a two-stage analysis:

**Stage 1: What should this delivery have taken?**
I trained a machine learning model (XGBoost) to predict the "ideal" delivery time for each order based only on information known at the time the order was placed (weather, traffic, distance, vehicle type, festival status, etc.). This model explained **over 80% of the variation in delivery times** (R² = 0.827) with an average error of under 4 minutes. This gave me a fair, condition-adjusted benchmark for every single order.

**Stage 2: How far off was the actual delivery, and why?**
For every order, I calculated the gap between the actual delivery time and the model's predicted "ideal" time. This gap is the real measure of operational performance, since it strips out factors the company can't control. I then tried to classify each delivery into on-time, slightly late, or severely late buckets in advance. This part of the model was less reliable (it could describe the pattern well after the fact, but couldn't predict it precisely in advance), an honest limitation I call out rather than hide.

## Key Findings

- **51.5% of orders were on time, 39.5% were slightly late, and 9% (about 3,100 orders) were severely late.** It's this severely-late group where the real operational problem lives.
- **Dispatching is the single biggest lever.** Orders assigned as one of three simultaneous deliveries to a driver took nearly twice as long on average (47.9 minutes) as solo deliveries (23.2 minutes).
- **Vehicle condition matters.** Deliveries made with poorly-maintained vehicles took about 5.7 minutes longer on average than those with well-maintained ones, a small-sounding number that adds up across thousands of daily orders.
- **Some delivery partners consistently run late**, even after accounting for conditions. Auditing partners with 10+ deliveries surfaced specific individuals who were reliably behind schedule, laying the groundwork for a data-driven partner performance scorecard.
- Expected factors did behave as expected. Festival orders took noticeably longer (45.6 vs. 26.1 minutes) and peak-hour traffic added a real but modest delay, confirming the model was capturing real-world dynamics correctly.

## Recommendations

1. **Cap simultaneous deliveries per driver at two** to reduce the compounding delay from over-batching orders.
2. **Enforce pre-shift vehicle condition checks** to eliminate the avoidable time penalty from poorly maintained vehicles.
3. **Build a residual-based delivery partner scorecard**, ranking partners by how much slower or faster they are than conditions predict, to identify coaching needs or performance issues.

## Repository Contents

- `Team_B3_Supply_Chain_Analysis.ipynb`: full analysis notebook (data cleaning, modeling, evaluation)
- `Zomato_Dataset.csv`: the delivery dataset used for the analysis

## Tools Used

Python, Pandas, XGBoost, Scikit-learn (Logistic Regression), and standard data visualization libraries.

---

*This project was completed as part of an MSBA (Master of Science in Business Analytics) coursework assignment focused on applying predictive modeling to a real-world operations problem.*