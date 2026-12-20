# ETL vs. ELT

## 1. What are ETL and ELT?

Both are data pipeline approaches used to move application data into a data warehouse for analytics.

The main difference is when data is transformed.

## 2. ETL — Extract, Transform, Load

1. **Extract:** Collect data from source systems.
2. **Transform:** Clean, filter, standardize, or reshape data.
3. **Load:** Store transformed data in the warehouse.

Example:

- Collect raw signup events.
- Remove unnecessary fields and standardize dates.
- Load clean signup records into the warehouse.

Advantages:

- Control data before it enters the warehouse.
- Can reduce stored data and downstream processing.
- Useful for stable and regulated data pipelines.

Limitations:

- Less flexible when requirements change.
- New analytical requirements may require pipeline changes or reprocessing.

## 3. ELT — Extract, Load, Transform

1. **Extract:** Collect data from source systems.
2. **Load:** Store raw data in the warehouse.
3. **Transform:** Clean and reshape data inside the warehouse.

Example:

- Load raw signup events.
- Use SQL or dbt to create clean analytical tables later.

Advantages:

- Retains raw data for future analysis.
- Supports faster experimentation.
- Analysts can create new transformations without changing the extraction pipeline.

Limitations:

- More raw data requires storage and governance.
- Transformations consume warehouse compute.
- Poorly managed data can make the warehouse messy.

## 4. ETL vs. ELT

| Dimension       | ETL                          | ELT                      |
| --------------- | ---------------------------- | ------------------------ |
| Order           | Transform → Load             | Load → Transform         |
| Stored data     | Primarily cleaned data       | Raw + transformed data   |
| Flexibility     | Lower                        | Higher                   |
| Experimentation | Slower                       | Faster                   |
| Best for        | Stable, controlled pipelines | Evolving analytics needs |

## 5. When to Choose

### ETL

Choose when:

- Data must be sanitized before warehouse storage.
- Regulatory requirements are strict.
- Schemas and transformations are stable.
- You need tight control over incoming data.

### ELT

Choose when:

- Product requirements change frequently.
- Teams need to explore new questions.
- Raw historical data is valuable.
- The warehouse supports scalable transformations.

Important: Both approaches require security, access controls, data governance, and retention policies.

## 6. Important Tools

- **Snowflake:** Cloud data warehouse.
- **BigQuery:** Google's managed data warehouse.
- **dbt:** Tool for managing SQL transformations inside a warehouse.

## 7. Key Terminology

- **Data pipeline:** Process that moves and prepares data between systems.
- **Extract:** Collect data from source systems.
- **Transform:** Clean, filter, and reshape data.
- **Load:** Store data in the destination.
- **Data warehouse:** Central system for analytical data.
- **Raw data:** Data collected before analytical transformations.
- **Transformation:** Process of converting raw data into useful structures.

## Staff+ Engineering Mindset

Choose the pipeline based on product stability, data sensitivity, compliance, cost, and team speed.

ETL prioritizes transformation before storage. ELT prioritizes loading first and transformation afterward.

**Key takeaway:** ETL = Transform before Load. ELT = Load before Transform.
