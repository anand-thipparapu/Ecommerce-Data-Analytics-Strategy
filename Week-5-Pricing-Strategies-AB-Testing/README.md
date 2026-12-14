# Week 5 – Evaluating Pricing Strategies Through A/B Testing Analysis

## Project Overview

This project evaluates how different pricing strategies influence customer conversion rates, revenue, and business profitability using an A/B testing framework.

The analysis compares three pricing strategies for an eCommerce business:

- **Control Group:** Standard price of ₹1,000.
- **Test Group A:** Discounted price of ₹900 (10% discount).
- **Test Group B:** Premium price of ₹1,050 (5% price increase with enhanced value).

The objective is to identify which pricing strategy provides the best business outcome, considering both customer conversion and contribution profit.

**Note:** All experiment data and results in this project are simulated for educational and analytical purposes. They do not represent actual company performance.

## Objectives

- Understand the A/B testing framework.
- Compare different pricing strategies.
- Define control and test groups.
- Develop null and alternative hypotheses.
- Calculate conversion rates, revenue, and contribution profit.
- Apply statistical testing to evaluate experiment results.
- Understand break-even pricing calculations.
- Provide data-driven business recommendations.

## Tools and Technologies

- Microsoft Word – Project documentation
- Python – Data analysis and statistical calculations
- SQL – Data aggregation and analysis concepts
- Microsoft Excel – Data organization and calculations
- Data Visualization – Charts and comparison of results

## Experiment Design

The experiment uses three groups, each containing 10,000 simulated visitors.

| Metric | Control | Discount | Premium |
|---|---:|---:|---:|
| Visitors | 10,000 | 10,000 | 10,000 |
| Price | ₹1,000 | ₹900 | ₹1,050 |
| Orders | 300 | 345 | 285 |
| Conversion Rate | 3.00% | 3.45% | 2.85% |
| Revenue | ₹300,000 | ₹310,500 | ₹299,250 |
| Contribution Profit | ₹120,000 | ₹103,500 | ₹128,250 |
| Profit per Visitor | ₹12.00 | ₹10.35 | ₹12.83 |

Assumed variable cost per order: ₹600.

## Key Findings

1. The discount strategy generated the highest number of orders and conversion rate.
2. The discount strategy generated lower contribution profit than the control group.
3. The premium strategy generated the highest contribution profit and profit per visitor.
4. The discount-versus-control conversion difference was not statistically significant at the 5% level in the illustrative test.
5. The premium-versus-control conversion difference was also not statistically significant.
6. A higher conversion rate does not necessarily mean higher profitability.

## Break-Even Analysis

- The discount strategy needs approximately a 4.00% conversion rate to match the control group's contribution profit per visitor, under the stated cost assumptions.
- The premium strategy needs approximately a 2.67% conversion rate to match the control group's contribution profit per visitor.

These calculations demonstrate why businesses should evaluate profitability alongside conversion rates.

## Statistical Methods

The project discusses:

- Hypothesis testing
- Two-proportion z-tests
- P-values
- Confidence intervals
- Sample size considerations
- Multiple-comparison adjustments
- Sample-ratio mismatch checks

The statistical results should be interpreted carefully because the dataset is simulated.

## Business Recommendations

- Avoid selecting a pricing strategy based only on conversion rate.
- Evaluate contribution profit per visitor as the primary business metric.
- Use discounts selectively for customer acquisition or ageing inventory.
- Test premium pricing when additional product value can justify a higher price.
- Run controlled experiments using real customer data before implementing pricing changes.

## Conclusion

This project demonstrates how A/B testing can support data-driven pricing decisions in eCommerce. Although the discount strategy increased conversion, the premium strategy achieved the highest contribution profit per visitor in the simulated experiment.

The main learning is that businesses should balance customer conversion, revenue, and profitability before choosing a pricing strategy.

