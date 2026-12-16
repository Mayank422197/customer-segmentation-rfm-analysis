# Customer Segmentation & RFM Analysis

**Portfolio project** | **Python and SQL customer analytics project** | **Status: Planned**

## Executive Summary

A customer segmentation project planned to group customers using Recency, Frequency, and Monetary value, then interpret the resulting behavioural segments for business use.

> **Project status:** This repository currently documents the project scope and intended approach. The analysis/application, source data, results, and screenshots will be added as the work is completed. No findings or business impact are claimed at this stage.

## Business Context

A single customer average hides meaningful differences in purchasing behaviour. RFM analysis offers a transparent way to describe how recently customers purchased, how often they purchased, and how much they spent.

## Analytical / Development Objectives

- Construct a customer-level purchase summary.
- Define a consistent analysis date and qualifying transaction rule.
- Calculate Recency, Frequency, and Monetary value.
- Create and interpret RFM-based customer segments.

## Key Business Questions

- How recently has each customer purchased?
- How frequently do customers place qualifying orders?
- What is the monetary value of each customer's purchases?
- How are customers distributed across RFM groups?
- Which segments may warrant different engagement strategies?

## Tools & Technology

`Python`  |  `Pandas`  |  `NumPy`  |  `MySQL`  |  `Matplotlib`

## Methodology

- Validate customer and transaction identifiers and the dataset grain.
- Define qualifying purchases and the analysis reference date.
- Aggregate transaction data to customer level.
- Score R, F, and M using documented bins or quantiles.
- Create segment labels and inspect segment size and value before interpreting them.

## KPI & Metric Framework

The following measures are proposed for the project. Final definitions will be aligned with the selected dataset, business rules, and available fields.

- Recency: days between the analysis reference date and the customer's most recent qualifying purchase.
- Frequency: count of qualifying orders for the customer.
- Monetary: sum of qualifying purchase value for the customer.
- Segment Share: customers in a segment divided by all eligible customers.
- Segment Revenue Share: segment monetary value divided by total eligible monetary value.

## Planned Deliverables

- SQL or Python customer aggregation workflow.
- Customer-level RFM table.
- Documented scoring and segment rules.
- Segment summary charts and business interpretation.

## Quality Assurance & Validation

- Check customer and order keys and transaction eligibility.
- Confirm reference date and date-window logic.
- Verify aggregation against sampled customer histories.
- Check quantile ties, empty bins, and segment assignment coverage.

## How the Work Can Support Decisions

- Use segments to frame differentiated engagement hypotheses.
- Review segment size and value before proposing campaign priorities.
- Treat RFM groups as descriptive segments, not fixed customer identities.

## Proposed Repository Structure

The structure below is a target organisation, not a claim that these files or folders already exist.

```
customer-segmentation-rfm-analysis/
|-- data/                 # Source/sample data (only where redistribution is permitted)
|-- analysis/             # Queries, notebooks, or analysis files
|-- outputs/              # Final reports, exports, or screenshots
|-- documentation/        # KPI definitions, data dictionary, and notes
|-- README.md
```

## Development Roadmap

- Confirm transaction dataset and eligibility rules.
- Build customer aggregation and RFM scores.
- Validate segments and create visual summaries.
- Document actionable hypotheses and limitations.

## Project Notes

- Dataset and source attribution will be documented when selected.
- Any assumptions, exclusions, and data-quality limitations will be stated.
- Results will be added only after they have been produced and validated.
- Sensitive or restricted data will not be committed to this public repository.

## Author

**Mayank**

- GitHub: [@Mayank422197](https://github.com/Mayank422197)
- Portfolio: [mayank422197.github.io](https://mayank422197.github.io/)

---

*This README will be updated as the project moves from planning to implementation and final analysis.*