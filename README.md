# Simphony Export Combiner

A small web tool that turns several Oracle Simphony import/export files into one Excel file for the customer.

## What it does
- Upload multiple CSV or Excel exports and preview each one
- Select and rename columns
- Join related tables by ID
- Supports menu items, employees, roles and hierarchy exports

## Overview
```mermaid
flowchart LR
  A[Simphony exports] --> B[Streamlit app] --> C[One Excel workbook]
```

## How it works

```mermaid
sequenceDiagram
  actor U as User
  participant A as Web app
  U->>A: Upload export files
  A-->>U: Preview each file
  U->>A: Select and rename columns
  A->>A: Join tables by ID
  A-->>U: Download one Excel file
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| Load | Reads CSV and Excel exports |
| Join | Links related tables by ID |
| Excel output | Writes the customer workbook |

## Engineering details

- Runs locally in the browser
- Start and stop scripts for Windows

**Stack:** Python, Streamlit

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
