---
name: market-sizing-analysis
description: Calculate TAM, SAM, and SOM for startup market opportunities using bottom-up, top-down, and value-theory methodologies. Use this skill when sizing a market, validating opportunity scale, or preparing market analysis for investors.
version: 1.0.0
---

# Market Sizing Analysis

Framework for calculating TAM, SAM, and SOM to evaluate startup market opportunities.

## The Three-Tier Framework

**TAM (Total Addressable Market)**
Total revenue opportunity if achieving 100% market share. Represents the entire universe of potential customers for the problem being solved.

**SAM (Serviceable Available Market)**
The portion of TAM that can realistically be targeted given current product capabilities, geographic focus, and business model constraints. Typically 10-30% of TAM.

**SOM (Serviceable Obtainable Market)**
Realistic market share achievable in 3-5 years accounting for competitive dynamics, sales capacity, and capital constraints. Use 2-6% of SAM as conservative baseline.

## Methodology Selection

### Bottom-Up (Most Credible for Investors)
Build from specific customer segments and pricing data upward.

```
TAM = Σ (Segment Size × % Who Have Problem × Willingness to Pay × Annual Value)
```

Best for: early-stage companies with specific customer profiles, B2B businesses, niche markets.

### Top-Down
Start from industry-level research and narrow down to your slice.

```
TAM = Industry Total × Relevant Sub-segment % × Geographic % × Product Category %
```

Best for: mature markets with existing analyst coverage, consumer markets, validating bottom-up estimates.

### Value Theory
Estimate based on value created for customers rather than current spending.

```
TAM = (Number of Target Customers) × (Economic Value Created per Customer per Year)
```

Best for: disruptive innovations replacing non-consumption, creating new categories.

## Calculation Templates

### B2B/SaaS
```
# Identify segments
Segment A: [Company Type] = X companies in US
Segment B: [Company Type] = Y companies in US

# Size each segment
Segment A TAM = X companies × avg seats/company × annual price/seat
Segment B TAM = Y companies × avg seats/company × annual price/seat

# Total TAM = Σ all segments
```

### Consumer
```
US Population: 335M
Target demographic: X% = Y people
% with problem: Z%
Target customers = Y × Z%
TAM = Target customers × annual spend per user
```

### Marketplace
```
Total category transaction volume = $X billion
% transacted through platforms = Y%
Expected take rate = Z%
TAM = X × Y% × Z%
```

## Data Sources

**Primary Sources (highest credibility):**
- Government data: Census Bureau, BLS, BEA, SEC filings
- Public company 10-Ks and investor days (comparable companies)
- Trade associations (often have member surveys)

**Secondary Sources:**
- Gartner, Forrester, IDC, Grand View Research (paid reports)
- McKinsey, Deloitte, PwC industry reports (free versions)
- Crunchbase/PitchBook for funding data
- LinkedIn for workforce/segment sizing

**Validation Techniques:**
- Cross-check 2-3 independent sources
- Test reasonableness: does SOM imply achievable revenue given team size?
- Compare to public company TAM claims at similar stage

## SAM Filters

Apply realistic constraints to TAM:
- Geographic: "US only initially" → multiply by ~25% of global
- Segment: "SMB only, not enterprise" → segment-specific %
- Capability: "English language only" → regional adjustment
- Regulatory: "HIPAA-compliant only" → compliance-ready subset
- Readiness: "tech-forward companies" → early adopter %

## SOM Estimation

```
Year 3 SOM = SAM × 1-3%  (conservative)
Year 5 SOM = SAM × 2-6%  (conservative)
```

Validate against:
- Sales capacity (# of reps × deals/rep/year × ACV)
- Capital constraints (can you afford to acquire this many customers?)
- Comparable company growth trajectories

## Quality Checklist

- [ ] Bottom-up calculation completed with explicit assumptions
- [ ] Top-down validation from 2+ independent sources
- [ ] All sources cited with publication dates
- [ ] SAM calculation shows specific filters applied
- [ ] SOM validated against sales capacity
- [ ] Growth rate sourced (CAGR)
- [ ] Assumptions section documents every key input
- [ ] Conservative and optimistic scenarios shown
