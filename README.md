# Enterprise Data Modeling and Star Schema Optimization

## From Fragmented Operational Tables to an Analytics-Ready Model

This project focuses on the layer behind every reliable dashboard: the data model. The original structure contained fragmented operational tables, repeated entities, mixed business processes, and complex relationship paths. The objective was to redesign it as a clearer dimensional model without changing the validated business totals.

## The Original Model

![Original fragmented data model](assets/before.png)

The starting model presented several analytical risks:

- Similar business entities were stored across separate tables.
- Orders and related details were distributed across multiple structures.
- Geographic and customer attributes were not organized into reusable dimensions.
- Relationship paths and filter directions were difficult to explain and maintain.
- Accurate DAX calculations were harder to build and validate.
- The model mixed operational storage logic with analytical reporting needs.

## Modeling Approach

The redesign followed a controlled process:

1. Audit the existing tables, columns, relationships, and business processes.
2. Create baseline measures to record important totals before transformation.
3. Identify the grain of each business process.
4. Separate measurable events into fact tables.
5. Build reusable dimensions for descriptive attributes.
6. Simplify relationship paths and apply clear one-to-many relationships.
7. Reconcile the new model with the baseline measures.

## The Optimized Model

![Optimized star schema](assets/after.png)

The final structure organizes the analytical model around clear fact and dimension tables.

### Fact tables

- Sales transactions
- Inventory activity
- Order lines
- Campaign activity
- Promotion coverage

### Dimension tables

- Customer
- Product
- Date
- Geography
- Campaign
- Order flags and statuses
- Target and reference dimensions

## Advanced Modeling Concepts

The project applied several practical dimensional modeling techniques:

- **Star schema:** fact tables are surrounded by reusable dimensions.
- **Junk dimension:** related low-cardinality flags and statuses are grouped together instead of being repeated across fact tables.
- **Factless fact:** relationships or events without a numeric measure can still be tracked analytically.
- **Accumulating snapshot:** process milestones can be stored and analyzed across their lifecycle.
- **Conformed dimensions:** shared dimensions provide consistent filtering across multiple business processes.

## Validation and Data Quality

Model optimization is not successful if the structure looks cleaner but the business results change. Before transformation, I created baseline measures for important totals. After the redesign, the same measures were recalculated and compared.

The validation process checked:

- Row counts and table grain
- Key uniqueness
- Relationship cardinality
- Missing and unmatched keys
- Business totals before and after transformation
- Filter behavior across the final model

## Business Value

The optimized model provides:

- Clearer relationships and filter paths
- Easier DAX development and debugging
- Reusable dimensions across report pages
- Better separation of business processes
- A more maintainable structure for future reporting
- A reliable foundation for scalable analytics

## Tools and Skills

`Power BI` `Power Query` `Dimensional Modeling` `Star Schema` `Fact Tables` `Dimension Tables` `Data Validation`

## Repository Content

- `assets/before.png` - original transactional model
- `assets/after.png` - optimized analytical model
- `project-overview.pdf` - complete project documentation

## Important Note

This repository documents the modeling approach and the before-and-after architecture. The project focuses on analytical structure, validation, and maintainability rather than a final dashboard design.

---

Built by **Mohamed Elantary**.
