# Simphony Export Combiner

A small web tool that turns several Oracle Simphony import/export files into one Excel file for the customer.

## What it does
- Upload multiple CSV or Excel exports and preview each one
- Select and rename columns
- Join related tables by ID
- Supports menu items, employees, roles and hierarchy exports

## Flow
```mermaid
flowchart LR
  A[Simphony exports] --> B[Streamlit app] --> C[One Excel workbook]
```

**Stack:** Python, Streamlit

---

*Portfolio showcase. No source code or customer data is included here. A demo and technical discussion are available on request.*
