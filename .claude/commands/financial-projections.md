---
description: Build a detailed 3-5 year financial model with revenue projections, cost structure, headcount planning, cash flow analysis, and three scenarios (conservative/base/optimistic). Produces investor-ready financial documentation.
---

Build a comprehensive financial model for the startup described below (or ask for context if not provided).

## Step 1: Gather Inputs

Ask for (if not already provided):
- Business model (SaaS, marketplace, e-commerce, services, consumer)
- Current metrics: MRR/ARR, customer count, churn rate, CAC, ARPU
- Pricing model and tiers
- Current team size and burn rate
- Cash on hand and funding history
- Key growth assumptions (expected monthly growth rate)
- Next funding target (amount, timing, use of proceeds)

## Step 2: Revenue Model (Cohort-Based)

Track each monthly cohort of new customers through their lifecycle:

```
Monthly New Customers = Prior Month Customers × Growth Rate
Monthly Churn = Active Customers × Monthly Churn Rate
Active Customers = Prior Active + New - Churned
MRR = Active Customers × ARPU
```

**Expansion Revenue** (for SaaS):
```
Expansion MRR = Active Customers × Expansion Rate × Average Expansion Amount
Net New MRR = New MRR + Expansion MRR - Churned MRR - Contraction MRR
```

Build monthly detail for Years 1-2, quarterly for Year 3, annual for Years 4-5.

**Gross Margin Targets by Model:**
- SaaS: 75-85%
- Marketplace: 60-70%
- E-commerce: 40-60%
- Services: 50-70%

## Step 3: Cost Structure

**COGS:**
- Hosting/infrastructure (% of revenue, typically 5-15% for SaaS)
- Payment processing (2-3% of revenue)
- Customer support costs
- Third-party API costs

**Sales & Marketing:**
- Sales team (salaries + commission)
- Marketing spend (paid acquisition, content, events)
- Tools and software
- CAC calculation: Total S&M / New Customers

**R&D:**
- Engineering salaries (typically 40-50% of headcount cost)
- Design and product
- Testing infrastructure

**G&A:**
- Executive salaries
- Finance, legal, HR
- Office and admin

## Step 4: Headcount Plan

Build role-by-role hiring timeline:

| Quarter | Role | Level | Base Salary | Start Date | Fully-Loaded Cost |
|---------|------|-------|------------|------------|-------------------|

Fully-loaded multiplier: Base × 1.3-1.4 (includes taxes, benefits, equipment)

## Step 5: Cash Flow Analysis

```
Monthly Burn = Total Expenses - Total Revenue
Cumulative Cash = Starting Cash - Cumulative Burn
Runway = Current Cash / Monthly Burn Rate
```

Identify:
- Break-even month
- Next fundraise trigger (when runway drops to 12-15 months)
- Total capital needed through profitability

## Step 6: Key Metrics Dashboard

Calculate monthly/quarterly:

| Metric | Formula | Target |
|--------|---------|--------|
| CAC | Total S&M / New Customers | Benchmark by model |
| LTV | ARPU × GM% / Churn Rate | LTV:CAC > 3.0 |
| CAC Payback | CAC / (ARPU × GM%) | < 18 months |
| Burn Multiple | Net Burn / Net New ARR | < 2.0 |
| Magic Number | Net New ARR / Prior S&M | > 0.75 |
| Rule of 40 | Growth% + Margin% | > 40% |

## Step 7: Three Scenarios

**Conservative (P10)** — 10th percentile outcome:
- 50% of base growth rate
- 20% higher CAC
- Churn 1.5x base assumption
- Pricing holds flat

**Base (P50)** — Most likely outcome:
- Model assumptions as stated
- Industry-average benchmarks

**Optimistic (P90)** — 90th percentile outcome:
- 150% of base growth rate  
- 15% CAC improvement (efficiency gains)
- Expansion revenue kicks in at Month 12
- Price increase of 10-15% at Month 18

## Step 8: Generate Report

---

# Financial Projections: [Company Name]

## Executive Summary
- **Year 3 ARR**: $X (base case)
- **Break-even**: Month X
- **Total capital needed**: $X
- **LTV:CAC at Year 2**: X.Xx

## Assumptions
[All key inputs and growth rate rationale]

## Revenue Projections
| | Y1 | Y2 | Y3 | Y4 | Y5 |
|-|----|----|----|----|-----|
| New Customers | | | | | |
| Total Customers | | | | | |
| MRR (EOY) | | | | | |
| ARR | | | | | |
| Revenue | | | | | |
| Gross Profit | | | | | |
| Gross Margin% | | | | | |

## Cost Structure
[Quarterly/annual breakdown by department]

## Headcount Plan
[Role-by-role hiring timeline with fully-loaded costs]

## Cash Flow
[Monthly burn, cumulative cash, runway]

## Key Metrics
[CAC, LTV, payback, burn multiple, magic number by quarter]

## Scenario Comparison
| Metric | Conservative | Base | Optimistic |
|--------|-------------|------|------------|
| Y3 ARR | | | |
| Break-even | | | |
| Capital needed | | | |

## Funding Requirements
[Raise size, timing, use of proceeds, runway created]

## Validation & Benchmarks
[Compare to public companies at similar stage]

---

Save the complete model for future updates and scenario testing.
