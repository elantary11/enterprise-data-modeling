# Enterprise Data Modeling: From Transactional Model to Star Schema

This project started with a Power BI model that had become difficult to understand and maintain. I reworked it into a dimensional structure with clearer facts, dimensions, and filter paths, while checking the results against baseline measures throughout the process.

## Before

![Transactional model before optimization](assets/before.png)

The original model contained fragmented operational tables, repeated business entities, and a dense relationship structure. Examples visible in the source include separate order-year tables, mixed invoice structures, and standalone geographic tables. This increased model complexity, introduced ambiguous filtering paths, and made analytical logic harder to maintain and validate.

## Transformation approach

- Established baseline validation measures before restructuring the model.
- Cleaned and reshaped source tables in Power Query.
- Consolidated repeated business entities into reusable dimensions.
- Reorganized analytical events into fact tables.
- Combined scattered status fields into a junk dimension where appropriate.
- Applied dimensional-modeling patterns, including snapshot and factless-fact concepts, to represent business processes more clearly.
- Rechecked the transformed model against the baseline measures to preserve business results.

## After

![Optimized analytical model](assets/after.png)

The resulting model separates facts from dimensions and gives the reporting layer a more understandable and maintainable structure. The redesign supports clearer DAX logic, more consistent filtering, and easier future extension.

## Main entities shown in the optimized model

- Fact sales
- Fact inventory
- Fact line order
- Fact campaigns
- Fact promotion coverage
- Customer, product, date, campaign, and order-related dimensions
- A `dim_order_flag` junk dimension that consolidates selected order-status attributes

The redesigned relationships are organized primarily around one-to-many paths from dimensions to facts. This reduces ambiguity and makes the intended analytical grain easier to understand. Performance should be benchmarked in the original model rather than claimed from the diagram alone.

## Tools and concepts

- Microsoft Power BI
- Power Query
- Dimensional modeling
- Star-schema design
- Fact and dimension tables
- Junk dimensions
- Snapshot modeling
- Validation measures
- Data-quality checks

## Why this project matters

A dashboard is only as reliable as the model behind it. This project shows the decisions I made while moving from an operational structure to a reporting model, and how I checked that those changes did not alter the intended business results.

## Repository note

The repository documents the before-and-after models. The `.pbix` file or sanitized model metadata can be added later when it is ready for public use.

## Author

Mohamed Elantary - Data Analyst and Data Engineering student  
[LinkedIn](https://www.linkedin.com/in/mohamed-elantary-data/) | [GitHub](https://github.com/elantary11)
