# How results are validated

Every Trichome result is checked before an operator sees it. The engine is proprietary; this page describes how its answers are tested, not how they are produced.

## Graded against a known truth

The retail module ships with a synthetic dispensary generator that builds a full two-year store (sales, loyalty customers, promotions, marketing spend, lots and a staff schedule) whose true answers are known: how much each channel really adds, how customers respond to discounts, which baskets break the purchase limit. Each model is scored against those answers, and the results are published as they are, including where a model is off. In the public demo, the channel estimates sit next to the true values, and the overstated marketing line is reported at its true value.

## The vertical plan is checked against planted answers

The fictional operator used for the vertical plan has two answers planted in it: one strain that is worse than its peers on yield, grade and cost, and a lab sized below what the oil products could use. The plan has to grow none of the first and run the second full, and it does. Further checks run on every change to the engine:

- every gram harvested is used, extracted, sold, lost to shrink or still on hand;
- no limit is exceeded in any week;
- the reported value of one more unit of a limit matches a second solve with that unit added;
- a small case worked by hand gives the same answer;
- the optimized planting still beats even planting when yields or demand come in 15% high or low.

The operator's inputs are listed with their basis: published figure, arithmetic on published figures, or assumption. Results are reported as a range across the least certain inputs, not as one number.

## The plan is run through simulated years

The vertical plan is also tested where it cannot grade itself. A separate simulation plays the operator week by week and hides what a real operation would hide: true yields, next week's customers and where prices are going. A policy sees stock on hand, the harvest just out of cure, past sales and today's prices, decides, and the simulation books what happens at that week's prices.

- Every policy faces the same simulated years and re-plans each week from what it can see.
- The first twelve weeks are run but not scored, so each policy is judged on crops it planted.
- In a world with nothing hidden, the simulation's books match a single long plan to within 0.2%, and the plan never asks for stock that is not there. Both checks run on every change.
- The rules the policies follow were adjusted on one set of simulated years and the published results come from another.

Results are reported as an average and a range across thirty simulated years, with the number of years each policy came out ahead.

## Backtested on history

Forecasts are tested the way they are used: trained on the past, scored on weeks the model has not seen, and compared with the 28-day run rate most buyers order from. On the sample store the weekly error is 14.3% against 15.8% for the run rate.

## Reported with ranges and caveats

Estimates that one store's data cannot pin down come with a range and a recommended check, such as a holdout test before moving marketing budget. Figures that rest on a judgment, such as how a one-week stockout snapshot annualizes, are labeled as such.

## Regulatory figures sourced and dated

State rules (Missouri purchase limits and equivalency, advertising restrictions) and federal tax status are recorded with their sources and the date they were checked, and are confirmed again at the start of each engagement. Tax and compliance outputs are estimates to review with a CPA and compliance team, not advice.

Sources checked December 19, 2026:
- Missouri DHSS, [Patient and consumer FAQs](https://health.mo.gov/safety/cannabis/faqs-patient.php)
- IRS, [Notice 2027-6](https://www.irs.gov/pub/irs-drop/n-27-06.pdf), the transition rules for Section 280E
- DEA, [Marijuana rescheduling regulatory actions](https://www.dea.gov/marijuana-rescheduling-regulatory-actions)

Sources last checked November 2026:
- Missouri DHSS, [Online advertising guidance](https://health.mo.gov/safety/cannabis/pdf/advertising-marijuana-product-online-guidance-063025.pdf)
- Federal Register, [document 2026-08176](https://www.federalregister.gov/documents/2026/04/28/2026-08176)
