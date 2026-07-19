---
name: startup-metrics-framework
description: Track, calculate, and optimize key performance metrics for SaaS, marketplace, consumer, and B2B startups from seed through Series A, including unit economics, growth efficiency, and cash management. Use this skill when defining a metrics framework, calculating CAC/LTV/burn multiple, benchmarking business health, or preparing metrics dashboards for investors or board reporting.
version: 1.0.0
---

# Startup Metrics Framework

Comprehensive guide to tracking, calculating, and optimizing key performance metrics for different startup business models from seed through Series A.

## Overview

Track the right metrics at the right stage. Focus on unit economics, growth efficiency, and cash management metrics that matter for fundraising and operational excellence.

## Universal Startup Metrics

### Revenue Metrics

**MRR (Monthly Recurring Revenue)**
```
MRR = Σ (Active Subscriptions × Monthly Price)
```

**ARR (Annual Recurring Revenue)**
```
ARR = MRR × 12
```

**Growth Rate**
```
MoM Growth = (This Month MRR - Last Month MRR) / Last Month MRR
YoY Growth = (This Year ARR - Last Year ARR) / Last Year ARR
```

**Target Benchmarks:**
- Seed stage: 15-20% MoM growth
- Series A: 10-15% MoM growth, 3-5x YoY
- Series B+: 100%+ YoY (Rule of 40)

### Unit Economics

**CAC (Customer Acquisition Cost)**
```
CAC = Total S&M Spend / New Customers Acquired
```
Include: Sales salaries, marketing spend, tools, overhead

**LTV (Lifetime Value)**
```
LTV = ARPU × Gross Margin% × (1 / Churn Rate)
```

**LTV:CAC Ratio**
```
LTV:CAC = LTV / CAC
```

Benchmarks:
- LTV:CAC > 3.0 = Healthy
- LTV:CAC 1.0-3.0 = Needs improvement
- LTV:CAC < 1.0 = Unsustainable

**CAC Payback Period**
```
CAC Payback = CAC / (ARPU × Gross Margin%)
```

Benchmarks:
- < 12 months = Excellent
- 12-18 months = Good
- > 24 months = Concerning

### Cash Efficiency Metrics

**Burn Rate**
```
Monthly Burn = Monthly Revenue - Monthly Expenses
```

**Runway**
```
Runway (months) = Cash Balance / Monthly Burn Rate
```
Target: Always maintain 12-18 months runway

**Burn Multiple**
```
Burn Multiple = Net Burn / Net New ARR
```

Benchmarks:
- < 1.0 = Exceptional efficiency
- 1.0-1.5 = Good
- 1.5-2.0 = Acceptable
- > 2.0 = Inefficient

## SaaS Metrics

### Revenue Composition
```
Net New MRR = New MRR + Expansion MRR - Contraction MRR - Churned MRR
```

### Retention Metrics

**Net Dollar Retention (NDR)**
```
NDR = (ARR Start + Expansion - Contraction - Churn) / ARR Start
```
Benchmarks: NDR > 120% = Best-in-class, NDR 100-120% = Good

**Gross Retention**
```
Gross Retention = (ARR Start - Churn - Contraction) / ARR Start
```
Benchmarks: > 90% = Excellent, 85-90% = Good

### SaaS-Specific Metrics

**Magic Number**
```
Magic Number = Net New ARR (quarter) / S&M Spend (prior quarter)
```
Benchmarks: > 0.75 = Efficient, 0.5-0.75 = Moderate, < 0.5 = Don't scale yet

**Rule of 40**
```
Rule of 40 = Revenue Growth Rate% + Profit Margin%
```
Benchmarks: > 40% = Excellent, 20-40% = Acceptable

**Quick Ratio**
```
Quick Ratio = (New MRR + Expansion MRR) / (Churned MRR + Contraction MRR)
```
Benchmarks: > 4.0 = Healthy, 2.0-4.0 = Moderate, < 2.0 = Churn problem

## Marketplace Metrics

**GMV (Gross Merchandise Value)**
```
GMV = Σ (Transaction Value)
```
Target: 20%+ MoM early-stage

**Take Rate**
```
Take Rate = Net Revenue / GMV
```
Typical ranges: payment processors 2-3%, e-commerce 10-20%, service marketplaces 15-25%

**Marketplace Liquidity**
- Fill Rate = % of requests resulting in transaction (target: > 80%)
- Repeat Rate = % of users transacting multiple times (target: > 60%)
- Time to Transaction: how long listing to sale/match

## Consumer/Mobile Metrics

**DAU/MAU Ratio**
```
DAU/MAU = DAU / MAU
```
Benchmarks: > 50% = Exceptional (daily habit), 20-50% = Good, < 20% = Weak

**Retention Curves**
- Day 1: % users returning next day
- Day 7: % active after 7 days
- Day 30: % active after 30 days (target: > 25% good, > 40% excellent)

**Viral Coefficient (K-Factor)**
```
K-Factor = Invites per User × Invite Conversion Rate
```
Benchmarks: K > 1.0 = Viral growth, K 0.5-1.0 = Strong referrals

## B2B Metrics

**Win Rate**
```
Win Rate = Deals Won / Total Opportunities
```
Target: 20-30% new sales team, 30-40% mature

**Pipeline Coverage**
```
Pipeline Coverage = Total Pipeline Value / Quota
```
Target: 3-5x coverage

**Sales Cycle by Segment:**
- SMB: 30-60 days
- Mid-market: 60-120 days
- Enterprise: 120-270 days

## Metrics by Stage

### Pre-Seed (PMF Focus)
Track: Active users, Day 7/30 retention, core engagement, NPS
Don't stress: Revenue, CAC, unit economics

### Seed ($500K-$2M ARR)
Track: MRR growth (15-20% MoM), CAC/LTV baseline, gross retention (>85%)
Start tracking: Sales efficiency, burn rate, runway

### Series A ($2M-$10M ARR)
Track: ARR growth (3-5x YoY), LTV:CAC > 3, NDR > 100%, burn multiple < 2.0, magic number > 0.5
Mature tracking: Rule of 40, sales efficiency, pipeline coverage

## Investor Metrics Dashboard Format

```
Current MRR: $250K (↑ 18% MoM)
ARR: $3.0M (↑ 280% YoY)
CAC: $1,200 | LTV: $4,800 | LTV:CAC = 4.0x
NDR: 112% | Logo Retention: 92%
Burn: $180K/mo | Runway: 18 months
```

Always include: current value, growth rate/trend, context (target or benchmark)

## Reporting Cadence

| Frequency | Metrics |
|-----------|---------|
| Daily | MRR, active users, sign-ups |
| Weekly | Growth rates, retention cohorts, pipeline |
| Monthly | Full metric suite, investor updates |
| Quarterly | Trend analysis, benchmarking, board reporting |

## Common Mistakes

1. **Vanity metrics**: Total users without retention, page views without engagement
2. **Too many metrics**: Track 5-7 core metrics intensely, not 50 loosely
3. **Ignoring unit economics**: CAC and LTV critical even at seed
4. **Not segmenting**: Break metrics by customer segment, channel, cohort
5. **Gaming metrics**: Optimize for real outcomes, not dashboard numbers
