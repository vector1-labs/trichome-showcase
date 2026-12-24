# Trichome: an optimization engine for cannabis operators

**Trichome** is Vector1's optimization engine for licensed cannabis operators. For operators who grow, process and retail, it plans the whole business as one system: which strain goes in each room each week, where each grade of each harvest goes, what to pack, and what fills your own shelves versus wholesale. For the stores, its retail module ranks what to change this week by dollars.

**[Agents demo](https://vector1.ai/demos/trichome-agents/)** · **[Vertical plan demo](https://vector1.ai/demos/trichome-vertical/)** · **[Retail module demo](https://vector1.ai/demos/trichome/)** · **[vector1.ai](https://vector1.ai)** · **Contact: brian@vector1.ai**

> This repository is a public showcase: documentation, sample outputs and links to the interactive demos on vector1.ai. The engine itself is proprietary.

## The vertical plan: grow, process and retail as one decision

Most vertically integrated operators plan each stage by habit: rotate every strain through the rooms about evenly, put tops in jars, smalls in pre-rolls and trim in the lab. Trichome solves all of it together, week by week, inside the limits the operator actually has: flowering canopy, flower and cure time, lab throughput, packaging hours, shelf share for the house brand and demand in each store.

On a fictional Missouri operator with 4 stores and 11,000 square feet of flowering canopy, over 40 weeks:

| Plan | Contribution | Gain |
|---|---:|---:|
| Rule of thumb: even rotation of strains, usual use of each grade | $5.69M | |
| Even rotation, plan chooses each grade's use | $7.15M | +26% |
| Plan chooses the room schedule and each grade's use | $7.65M | +34% |

What changes:

- **A room schedule.** Every weekly room gets one strain, so the plan is a schedule a grow can follow. Whole rooms cost $31K over the 40 weeks against planting any fraction of a room, 0.4% of contribution.
- **Planting.** The rooms go to three of the six strains. The strain that yields less, grades worse and costs more than its peers gets none.
- **Grade allocation.** 64% of smalls go to the extraction lab, against none under the rule of thumb, because oil products earn more per gram than another pre-roll.
- **Limits.** Canopy and the lab are full every week. Rooms one percent larger are worth $893 a week and one percent more lab throughput $133. Packaging labor has slack, so another shift is worth nothing.
- **Channels.** For each product family, how much fills the operator's own shelves and how much goes to contract and spot wholesale.

### Tested in simulated years

A plan scored by its own model proves little. So Trichome is also run through a simulated operator it cannot see into: each week it gets what an operator would know, decides, and then lives with what happens. Yields differ from the sheet and vary from run to run, some harvests fail testing, customers do not follow the forecast, shelf prices fall about 8% a year, more in some years and less in others, and bulk prices dip when the state harvest peaks. The simulation keeps the books, and every policy re-plans each week.

Thirty simulated years, each policy facing the same yields, customers and prices:

| Policy | Realized contribution, average year | Gain | Range across years | Years ahead |
|---|---:|---:|---:|---:|
| Rule of thumb | $5.38M | | | |
| Even rotation, plan chooses each grade's use | $7.07M | +31.5% | +26.8% to +35.8% | 30 of 30 |
| Plan chooses rooms and grades | $7.70M | +43.2% | +31.7% to +52.4% | 30 of 30 |

The plan earned $1.74M to $2.84M more than the rule of thumb in a year. Grade allocation is the larger and steadier part. Choosing the rooms added 8.9% on top and was ahead of plain rotation in all 30 years, by as little as 1.1%.

One operator is one result, so the same test was run on five fictional operators. Three differ in how much canopy and lab stand behind each store. Two live on wholesale: a cultivator with no stores and no lab, and a wholesale-led brand house whose outside accounts have demand of their own.

The rule of thumb is a weak opponent for anyone who already plans the grow, so there is a harder one. The **fixed plan** chooses the strain mix once from the operator's own sheet, keeps it all year, and still lets the plan allocate grades each week.

| Operator | Stores | Canopy, sq ft | Rule of thumb | Fixed plan | Agents | Plan re-chosen weekly | Weekly plan over rule of thumb | Agents over fixed plan | Approvals a year |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Grower with one store | 1 | 5,000 | $1.77M | $2.27M | $2.38M | $2.38M | +34.5% | +4.8% | 1.7 |
| Mid-size operator | 4 | 11,000 | $5.38M | $7.44M | $7.66M | $7.70M | +43.2% | +3.1% | 1.4 |
| Retail chain with one grow | 10 | 22,000 | $12.14M | $17.14M | $17.60M | $17.72M | +46.2% | +2.7% | 1.4 |
| Cultivator with no stores | 0 | 15,000 | $3.76M | $4.23M | $4.38M | $4.46M | +18.6% | +3.9% | 1.1 |
| Wholesale-led brand house | 6 | 30,000 | $13.13M | $20.52M | $21.06M | $21.34M | +62.9% | +2.7% | 1.4 |

Figures are average realized contribution over 30 simulated years. Against the rule of thumb the weekly plan was ahead in 150 of 150 simulated years. Against the fixed plan it was ahead in 132 of 150, by +3.4% to +5.7% on average, and behind by as much as 10% in a single year. For an operator who already picks strains well and allocates grades with a plan, that is the honest size of what re-planning adds. The cultivator gains least: with no lab there is little to decide about grades.

### Agents: a standing plan, kept current, with a person approving changes

A plan that re-chooses the rooms every week is not how a grow runs. A room plan is something a head grower agrees to and then follows. Trichome's agents turn the optimizer into that kind of tool.

- **They watch** harvests, demand at the stores and from outside accounts, prices, failed tests and orders at risk, and speak up when something has moved and stayed moved.
- **Routine work runs by itself.** Where each grade goes, what the lab runs, and what gets packed and sold are re-planned every week.
- **Room changes go to a person.** The optimizer prices the change in dollars. Small or unprofitable changes are dropped, and the rest wait for a yes.
- **Everything is on the record,** in a log that shows if an entry was altered.

Across the same 150 simulated years the agents were ahead of the fixed plan in 112, by +2.7% to +4.8% on average, asking a person about 1.1 to 1.7 times a year. The [agents demo](https://vector1.ai/demos/trichome-agents/) replays one simulated year week by week.

The agents read an operator's data through a mapping from its own tables onto a small shared vocabulary, so the operator keeps its systems and its data model. In the simulation the person approves every proposal that reaches them; a real approver will not.

The fall in prices and the seasons of supply and demand come from state open data. How much yields swing, how often tests fail and how big event weeks are remain assumptions. These are simulated operators, not a real one.

**How much to trust the 34%.** The operator is fictional and describes no company. Its store sales, category mix, shelf prices, canopy and yield range follow published Missouri and survey figures. Most of its costs, capacities and wholesale prices are assumptions: of 22 inputs, 5 are published figures, 2 are arithmetic on published figures and 15 are assumed. Across the range of published bulk flower prices ($0.75 to $3.73 a gram) the gain runs from 40% to 32%, and across every combination in the demo from 24% to 43%. The ranking of the three plans does not change. The size of the gap depends on numbers only an operator has, and [the demo](https://vector1.ai/demos/trichome-vertical/) lists every input with its source.

## The retail module: what it finds in one store

On a two-year synthetic Missouri-style dispensary (about $7.8M a year in revenue, 11% medical), Trichome identified $231K a year in profit opportunities. Because the store is synthetic, every line can be graded against the known answer, and the marketing line is overstated, so a fair total is **about $182K a year**, plus $80K of aging stock recovered and $48K of cash released:

| Area | Finding | Annual value |
|---|---|---:|
| Marketing | Shift the same budget toward SMS and menu listings, away from saturated billboards and events | $115K estimated, $66K true |
| Inventory | Stockouts on top sellers before the next delivery | $63K |
| Finance | 280E: federal tax at stake if the medical side is set up as a separate, DEA-registered business under IRS Notice 2027-6 | $61K, conditional, not in the total |
| Operations | Staffing to traffic: fewer paid hours, 82% to 89% of customers served within two minutes | $27K |
| Marketing | 17 of 21 promotions lost margin once sales that would have happened anyway are counted | $26K |
| Inventory | Markdowns that clear aging lots before their freshness window closes | $80K recovered |
| Inventory | Cash in stock that can't sell in 90 days | $48K one-time |
| Compliance | Sales over Missouri's 3 oz adult-use limit and medical 30-day limit | license risk |

*Updated December 19, 2026. IRS Notice 2027-6, effective December 18, made the medical 280E deduction conditional for stores that sell both medical and adult-use. The $61K line moved out of the total, which was $293K before.*

### What the retail module covers

**Inventory.** A forecast for every product that accounts for weekdays, cannabis holidays and the promo calendar. A weekly reorder list that never buys more than will sell while fresh. A markdown list for lots that will age out at full price, and the cash tied up in slow stock.

**Marketing.** Which promotions made money and which gave margin away. What each compliant channel (SMS, email, menu listings, billboards, events) actually added, with a range, and a better split of the same budget. Loyalty segments, lifetime value and a win-back list. A screen for ad copy against health-claim, minor-appeal and state imagery rules.

**Operations.** Budtenders needed each hour for a service standard you choose, compared with the schedule you run, plus a 4/20 plan from your own past traffic. A purchase-limit audit in flower-equivalent grams. Store KPIs: GMROI, turns, basket, item price trend.

**Finance.** Federal tax under 280E as one mixed business (the default for a dual-license store under IRS Notice 2027-6), with a separate medical business that qualifies, and after full rescheduling, under each expense allocation method, for stores working with their CPA.

## Running it on a real operator

1. A short call about your facilities, licenses and the decision that costs you most.
2. An agreement. Nothing leaves your control before it is signed.
3. For the vertical plan and the agents: one planning workbook, a mapping from your own tables, and a weekly export of those tables. For the retail module: 12 to 24 months of exports (POS, seed-to-sale, promotions, marketing, schedule).
4. Each week: a brief with what to plant, where each grade goes, what to pack and sell, and any room change waiting for your answer. Over the proof: a scorecard of what was recommended against what was done.

Your data stays in your systems. The engine runs as a sealed, licensed build.

## Documentation

- [How results are validated](docs/validation.md)
- [What data we need](docs/data-we-need.md)
- [Agents demo](https://vector1.ai/demos/trichome-agents/)
- [Vertical plan demo](https://vector1.ai/demos/trichome-vertical/)
- [Retail module demo](https://vector1.ai/demos/trichome/)

## About

Vector1 is a research, applied science and machine learning lab in Kansas City. Contact brian@vector1.ai.

Demo data is synthetic or fictional. Outputs are estimates for decision support, not legal, tax or compliance advice. © 2026 Vector1. All rights reserved.
