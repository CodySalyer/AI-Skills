# Strategy and economics

## Product strategy session

Use for a new product, a strategic reset, annual planning, or a major investment decision.

1. Establish the business objective, product outcome, stage, target market and timeframe. Identify who owns the decision.
2. Describe the target customer and job, their existing alternatives and the specific advantage the product can plausibly deliver. Use locally supplied market evidence.
3. Validate the problem. Review customer evidence, identify opportunities, and separate observed behavior from beliefs. Use the discovery reference as needed.
4. Compare solution bets and their economics, risks, counterfactuals, and validation needs. Record where the organization chooses to play and what it explicitly excludes.
5. Translate the chosen direction into measurable outcomes, investment decisions, and a sequenced roadmap. Check capacity, dependencies, and decision checkpoints.

Strategy brief

| Section | Include |
|---|---|
| Diagnosis | Customer and business situation, constraints, evidence |
| Direction | Chosen segment, unmet need, distinctive value, strategic choices |
| Outcome | Baseline, intended target, timeframe, metric owner |
| Bets | Opportunity, rationale, alternatives, cost, risks |
| Sequence | Now / Next / Later with learning and decision gates |
| Accountability | Decision owner, contributors, open assumptions |

Use different objectives for different products or segments. Separate an enduring vision from measurable near-term outcomes. Revisit direction when evidence invalidates the assumptions that made it attractive.

## Strategic lenses

Choose the lens that answers the decision.

- **Ansoff matrix** — existing product/existing market (penetration), new product/existing market (product development), existing product/new market (market development), new product/new market (diversification). For each plausible option, specify target, growth hypothesis, evidence, investment, risk, and a small initial test. Compare feasibility and uncertainty before sequencing.
- **SWOT** — internal strengths and weaknesses, external opportunities and threats. Pair strengths with opportunities to identify offensive moves, weaknesses with threats to reduce exposure, and cross the remaining quadrants where useful.
- **Porter's Five Forces** — assess rivalry, substitutes, entrants, supplier power, and buyer power. Define the industry and value chain, distinguish competitors from substitutes, assess each force with evidence, and conclude where profit or bargaining power accrues.
- **PESTEL** — political, economic, social, technological, environmental and legal factors. Give each signal a time horizon, impact, likelihood, evidence and action or monitoring trigger. Mark missing or outdated evidence.

Detailed local evidence methods are in [market-intelligence.md](market-intelligence.md).

## TAM / SAM / SOM

Define the product category, buyers, geography, period, currency and revenue unit first. Use comparable annual figures throughout.

- TAM (total addressable market) = all eligible buying units × annual revenue per unit, or a supplied top-down market estimate.
- SAM (serviceable addressable market) = TAM × eligible share, or sum of bottom-up revenue opportunities within actual segment, geography and capability constraints.
- SOM (serviceable obtainable market) = SAM × achievable share within a specified timeframe. Prefer a bottom-up estimate from reachable accounts, conversion, sales capacity, deployment capacity and retention when available.

Check that sums avoid overlapping buyers, each share is in [0,1], SOM ≤ SAM ≤ TAM and units are consistent. Distinguish revenue pool from customer count. Use lower/base/upper scenarios with different explicit drivers. Top-down and bottom-up estimates can be compared as a sanity check.

Illustrative calculation only: 10,000 eligible accounts × $1,200/year = $12M TAM. A 25% serviceable share gives $3M SAM. Capturing 8% of SAM over an agreed horizon gives $240K annual SOM.

Output: scope, method, input table with sources and assumptions, TAM/SAM/SOM formulas and amounts, time to capture, constraints, sensitivity, and evidence to obtain.

## Financial health and metrics

Use user-supplied management or finance figures. Keep recurring revenue separate from one-time revenue. State currency, month/quarter/year, cohort and expense allocation basis. Derive only metrics whose inputs are available.

| Metric | Working definition |
|---|---|
| MRR / ARR | Subscription recurring revenue normalized per month / MRR × 12; document exclusions |
| Revenue growth | (current period revenue − prior period revenue) / prior period revenue |
| ARPU / ARPA | Period revenue divided by users / accounts in its stated denominator |
| ACV | Recurring contract value annualized, excluding one-time charges unless stated |
| Logo churn | Accounts lost during period / accounts at period start |
| GRR | (starting cohort recurring revenue − churn − contraction) / starting cohort recurring revenue |
| NRR | (starting cohort recurring revenue − churn − contraction + expansion) / starting cohort recurring revenue |
| Gross margin | (revenue − cost of goods sold) / revenue |
| CAC | Allocated sales and marketing acquisition cost / new customers acquired; align spend with acquisition lag |
| LTV estimate | Monthly ARPA × gross margin fraction / monthly logo churn fraction, conditional on stable churn and economics |
| CAC payback | CAC / monthly gross profit per new account |
| LTV:CAC | Estimated lifetime gross profit / CAC |
| Net burn | Cash outflows − inflows over a defined period |
| Cash runway | Available unrestricted cash / typical positive monthly net burn |
| Burn multiple | Net cash burn / net new ARR over the same period |
| Rule of 40 | Annual revenue growth percentage + specified profitability margin percentage |
| SaaS magic number | 4 × quarter-over-quarter change in recurring revenue / preceding quarter's sales and marketing expense, if using quarterly revenue |
| ROI | (incremental total benefits − incremental total costs) / incremental total costs for the stated horizon |

For the magic number, distinguish quarterly recurring revenue from ARR. If using ARR change, do not annualize it again. Use percentage points where two percentages are added. Undefined denominators and unreliable LTV assumptions should be flagged. Reconcile MRR movement with opening MRR, new revenue, expansion, contraction, reactivation (if separately counted), churn, and ending MRR.

Business health diagnosis: inspect growth and net new revenue by segment, retention/expansion by cohort, acquisition efficiency, margins, cash and capacity. Compare against internal trend, plan and supplied benchmarks appropriate to the business stage. Prioritize the most decision-relevant bottleneck and propose an owner, leading signal and review date.

## Feature investment and pricing

For an investment decision, identify incremental revenue, conversion, retention, or operational savings, plus one-time development and ongoing service, support, maintenance and opportunity costs. Calculate low/base/high outcomes and break-even. Include strategic alignment, customer value, dependencies, risks and alternative use of resources. Avoid double-counting overlapping benefits.

For proposed pricing or packaging changes, establish existing price, eligible accounts, utilization, discounts, unit costs, current revenue and churn. Compare baseline and proposed price/volume/retention/margin scenarios by segment, including customer migration, grandfathering, cannibalization, partner and contractual impacts. Define willingness-to-pay evidence required, pilot cohort, success criteria, protections, and rollback. Keep proposed prices distinct from verified competitor prices.

## Growth and business response

- Organic growth: diagnose the constraint across acquisition, activation, retention, expansion and referral. Compare cohort performance and segment economics. Select an intervention addressing the bottleneck and define a leading metric and guardrail.
- Acquisition: compare fully loaded CAC, conversion, payback, gross profit, customer quality, repeatability and diminishing returns by channel. Recommend scale, small test, optimize or stop based on available evidence.
- Financial review: present historical actuals separately from forecasts, name owners for assumptions, and identify the decision that the analysis enables.
