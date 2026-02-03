# Logistics Fulfillment Data Modeling Project

## Overview
This project demonstrates the design and implementation of an analytical data model for a logistics fulfillment system. The objective is to transform raw transactional order data into a dimensional model that supports reliable analytical querying around order fulfillment performance, costs, and delivery timelines.

The entire workflow is implemented in a single Databricks notebook for clarity and reproducibility, covering raw data preparation, dimensional modeling, fact table construction, and analytical validation.

---

## Grain Definition
**One row in the fact table represents one item within an order and its complete fulfillment lifecycle.**

---

## Modeling Approach
The project follows a structured modeling approach:

1. **Order-Based Table (OBT)**
   - Acts as the raw analytical source
   - Contains order, item, warehouse, user, payment, and fulfillment lifecycle data
   - No surrogate keys or aggregations applied at this stage

2. **Dimension Tables (Silver Layer)**
   - Dimensions derived from the OBT using natural keys
   - Surrogate keys generated for analytical joins
   - Snowflaked where appropriate to reduce redundancy

   Dimensions include:
   - `dim_user`
   - `dim_item`
   - `dim_category`
   - `dim_warehouse`
   - `dim_region` (modeled at city level)
   - `dim_payment_mode`

3. **Procedural Fact Table**
   - `fact_fulfillment` captures the order fulfillment lifecycle
   - Stores lifecycle milestone dates (order, confirmation, dispatch, delivery)
   - Stores measures such as order value and cost
   - References all dimensions using surrogate keys only

Natural keys are used only during ETL for surrogate key lookup. Analytical queries operate exclusively on surrogate keys.

---

## Schema Overview
The final analytical schema consists of:
- A central procedural fact table (`fact_fulfillment`)
- Snowflaked dimensions for items and warehouses
- Low-cardinality lookup dimensions for payment mode

The complete data model is documented in the ER diagram included in the `diagrams/` directory.

---

## Analytical Validation
The model was validated using analytical SQL queries to ensure correctness and usability, including:
- Revenue by region
- Average delivery time by warehouse
- Top-performing items by revenue
- Order distribution by payment method
- Fact and OBT row-count integrity checks

These queries confirm correct grain, joins, and metric behavior.

---

## Tools & Technologies
- Databricks SQL
- Delta Lake
- Lucidchart (data model diagram)
- GitHub for version control

---

## Design Decisions & Assumptions
- Region is modeled at the city level to align with warehouse operations
- Payment instances are not tracked; analysis is performed at the payment-method level
- The model is designed for analytical workloads, not transactional (OLTP) use cases

---

## Project Structure
- All transformations, table creation, and validation queries are implemented in a single Databricks notebook
- This was a deliberate choice to keep the full modeling workflow easy to follow and reproducible

---

## Author
Divjyot Singh Suri
