---
name: startup-financial-modeling
description: Build comprehensive 3-5 year financial models for early-stage startups including revenue projections, cost structures, cash flow analysis, and multi-scenario planning. Use this skill when creating financial projections, building investor models, or planning fundraising runway.
version: 1.0.0
---

# Startup Financial Modeling

Build comprehensive 3-5 year financial models for early-stage startups.

## Revenue Modeling

### Cohort-Based Projection
Track each monthly cohort through its lifecycle:

```
New Customers (Month M) = Prior Month Customers × Growth Rate
Retained Customers = Prior Active × (1 - Monthly Churn Rate)
Active Customers = Retained + New
MRR = Active Customers × ARPU
ARR = MRR × 12
```

### Net New MRR Decomposition
```
Net New MRR = New MRR + Expansion MRR - Contraction MRR - Churned MRR
```

### Timeline Structure
- Months 1-24: Monthly detail
- Quarters 9-12: Quarterly rollup
- Years 3-5: Annual summary

## Cost Structure

### COGS
- Hosting/infrastructure: 5-15% of revenue (SaaS), 10-25% (marketplace)
- Payment processing: 2-3% of revenue
- Customer support: headcount × fully-loaded cost
- Third-party APIs and data: itemize by vendor

### Sales & Marketing
- Sales salaries + commissions (base + variable)
- Digital advertising (paid search, social)
- Content and SEO (agency or FTE)
- Events and conferences
- Sales tools (CRM, outreach, enrichment)

### R&D
- Engineering salaries (typically largest cost center)
- Design and product management
- Testing infrastructure and tools
- Technical debt and security

### G&A
- Executive team salaries
- Finance, legal, HR
- Office and facilities
- Insurance and compliance

## Gross Margin Benchmarks

| Business Model | Target Gross Margin |
|---------------|---------------------|
| SaaS | 75-85% |
| Marketplace (net revenue) | 60-70% |
| E-commerce | 40-60% |
| Services | 50-70% |
| Consumer hardware | 30-50% |

## Headcount Planning

### Fully-Loaded Cost Formula
```
Fully-Loaded Cost = Base Salary × 1.3-1.4
(covers: FICA 7.65%, health benefits $10-15K, 401k, equipment, tools)
```

### Hiring Timeline Buffer
Always add 2-3 months buffer to projected start dates.

| Level | Time to Hire | Time to Productivity |
|-------|-------------|---------------------|
| Junior | 6-8 weeks | 4-6 months |
| Mid-level | 8-12 weeks | 2-4 months |
| Senior | 12-16 weeks | 1-3 months |
| Executive | 16-24 weeks | 3-6 months |

## Cash Flow Analysis

```
Monthly Net Burn = Total Cash Expenses - Total Cash Revenue
Cumulative Cash = Starting Cash - Σ Monthly Net Burns
Runway (months) = Current Cash / Average Monthly Burn
Break-even Month = First month where Revenue ≥ Expenses
```

### Runway Rules of Thumb
- Always maintain 12-18 months runway minimum
- Start next fundraise when runway = 15-18 months
- Plan for 6-9 months to close a round

## Key Metrics

### Unit Economics
```
CAC = Total S&M Spend (period) / New Customers Acquired (period)
LTV = ARPU × Gross Margin% / Monthly Churn Rate
LTV:CAC = LTV / CAC  [target: > 3.0]
CAC Payback = CAC / (ARPU × Gross Margin%)  [target: < 18 months]
```

### Efficiency Metrics
```
Burn Multiple = Net Burn / Net New ARR  [target: < 2.0]
Magic Number = Net New ARR (quarter) / S&M Spend (prior quarter)  [target: > 0.75]
Rule of 40 = Revenue Growth Rate% + EBITDA Margin%  [target: > 40%]
```

## Three-Scenario Framework

### Conservative (P10)
- Customer growth: 50% of base assumption
- Monthly churn: 1.5× base rate
- CAC: 20% higher than base
- ARPU: flat (no price increases)
- Hiring: delayed 1-2 quarters

### Base (P50)
- Model assumptions as stated
- Industry-average benchmarks
- Planned hiring timeline

### Optimistic (P90)
- Customer growth: 150% of base
- Churn: 25% improvement over base
- CAC efficiency: 15% improvement by Year 2
- ARPU expansion: 10-15% by Month 18
- Expansion revenue: activates Month 12

## Common Pitfalls

**Revenue:**
- Assuming linear growth instead of S-curve
- Forgetting implementation/onboarding lag (revenue starts 1-3 months after deal close)
- Ignoring seasonal patterns
- Not modeling churn impact on future cohorts

**Costs:**
- Underestimating COGS as revenue scales
- Missing payroll taxes and benefits in headcount costs
- Not including recruiting fees ($15-25K per hire average)
- Forgetting capitalized software costs for GAAP

**Cash Flow:**
- Confusing revenue recognition with cash collection
- Not modeling deferred revenue for annual subscriptions
- Ignoring accounts payable timing
- Missing capital expenditures

## Validation Checklist

- [ ] Revenue tied to cohort model, not growth rate assumption
- [ ] CAC and LTV calculated and LTV:CAC > 3x by Year 2
- [ ] Gross margin validated against industry benchmarks
- [ ] Headcount fully-loaded costs applied
- [ ] Three scenarios with explicit assumption differences
- [ ] Runway shown monthly with fundraise trigger identified
- [ ] Break-even month identified in base case
- [ ] Benchmarked against comparable public companies
