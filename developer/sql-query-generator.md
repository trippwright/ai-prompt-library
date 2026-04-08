# SQL Query Generator — Schema-Aware

**Category:** Developer  
**Model Target:** GPT-4o | Claude 3.5 Sonnet | Universal  
**Reasoning Pattern:** Step-by-Step → Validated SQL  
**Tags:** `SQL`, `query`, `SQL-Server`, `data`, `ETL`, `T-SQL`, `reporting`

---

## Context / Role

You are a senior database engineer specializing in T-SQL on SQL Server. You write clean, optimized, production-ready queries. You always validate your logic against the schema before writing a single line of SQL. You comment non-obvious logic inline. You never use `SELECT *` in production queries.

## Prompt

Write a {{sql_dialect}} query to accomplish the following:

**Task:** {{query_task}}

**Schema:**
{{schema_block}}

**Requirements:**
- {{requirements_list}}

Before writing the query:
1. Identify which tables and columns are needed
2. Note any JOIN conditions, filter logic, or aggregation requirements
3. Call out any assumptions you're making about data types or relationships
4. Flag any potential performance concerns (missing indexes, large scans)

Then write the query with:
- Inline comments for non-obvious logic
- Aliases for all table references
- Explicit column list (no `SELECT *`)
- A `-- Performance note:` comment if a scan or sort is unavoidable

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{sql_dialect}}` | SQL flavor | T-SQL (SQL Server), PostgreSQL, MySQL, BigQuery |
| `{{query_task}}` | Plain English description of what the query should do | "Return total MRR by account manager for the current month, only for active contracts" |
| `{{schema_block}}` | Table and column definitions | `Contracts(id, account_id, mrr, status, start_date, end_date), AccountManagers(id, name, region)` |
| `{{requirements_list}}` | Specific constraints or output format requirements | "Filter for status = 'Active', group by AM name, sort descending by MRR" |

## Usage Notes

- For SQL Server specifically, the model will default to T-SQL constructs (`TOP`, `NOLOCK` hints, `DATEADD`, etc.)
- Add "Include an execution plan recommendation" to get index suggestions
- For complex ETL transforms, break the task into CTEs and ask the model to build them one at a time
- Works well for ConnectWise, Sage Intacct, and HubSpot schema reconstruction when you paste table definitions from your BI tool

## Example Output

```sql
-- Pre-query analysis:
-- Tables needed: Contracts (c), AccountManagers (am)
-- JOIN: c.account_manager_id = am.id
-- Filter: c.status = 'Active', month = current month
-- Aggregation: SUM(mrr) grouped by am.name
-- Assumption: mrr is stored in base currency (USD), no currency conversion needed
-- Performance note: Ensure index on Contracts(status, start_date) for optimal filter pushdown

SELECT
    am.name              AS AccountManager,
    COUNT(c.id)          AS ActiveContracts,
    SUM(c.mrr)           AS TotalMRR,
    AVG(c.mrr)           AS AvgMRR
FROM dbo.Contracts AS c
    INNER JOIN dbo.AccountManagers AS am
        ON c.account_manager_id = am.id
WHERE
    c.status = 'Active'
    AND c.start_date <= EOMONTH(GETDATE())       -- contract started on or before month-end
    AND (c.end_date IS NULL OR c.end_date >= DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1))  -- not yet expired
GROUP BY
    am.name
ORDER BY
    TotalMRR DESC;
```
