# Enterprise Data Modeling: From Transactional Model to Star Schema

This project started with a transactional model that had become difficult to understand, validate, and maintain. I reworked it into a dimensional structure with explicit business grain, clearer facts and dimensions, and controlled filter paths. The goal was not to make the diagram look simpler; it was to make each analytical question traceable to the right table and relationship.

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

## Modeling decisions

### Define the grain first

Each fact table is treated as a defined business process rather than a generic data dump. Sales and order-line facts represent transactional activity, inventory represents a point-in-time stock view, and campaign facts represent campaign-level activity. Stating the grain prevents accidental double counting when measures combine sales, inventory, and promotion data.

### Keep dimensions reusable

Customer, product, date, campaign, geography, and order-status attributes are kept in dimensions so the same business definitions can be reused across multiple facts. This is preferable to repeating descriptive columns in every operational table, where small inconsistencies can create different answers to the same question.

### Make filter paths intentional

The redesigned relationships primarily follow one-to-many paths from dimensions to facts. This makes filter direction easier to reason about and reduces the ambiguity created by multiple routes between operational tables. Any many-to-many requirement is handled explicitly rather than hidden inside an accidental relationship loop.

### Treat status combinations as a business concept

The `dim_order_flag` table consolidates selected order-status attributes into a controlled dimension. This keeps status logic visible and reusable instead of scattering it across unrelated tables and measures.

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

A dashboard is only as reliable as the model behind it. This project shows the decisions made while moving from an operational structure to a reporting model, how the analytical grain was preserved, and how baseline totals were checked before and after the redesign. It also documents an important limitation: performance improvements should be benchmarked with the actual report and workload rather than claimed from a diagram alone.

## Repository note

The repository documents the before-and-after models. The `.pbix` file or sanitized model metadata can be added later when it is ready for public use.

## Author

Mohamed Elantary - Data Analyst and Data Engineering student  
[LinkedIn](https://www.linkedin.com/in/mohamed-elantary-data/) | [GitHub](https://github.com/elantary11)
