# Lokesh S · Data Engineer

I write SQL for reporting and build data pipelines in Snowflake. I’m interested in the moments when a query runs successfully but the numbers are wrong.

**SQL · Snowflake · Python · ETL · AWS**

### Three problems you can reproduce

| Question | Approach | Result |
|---|---|---|
| [Why did a $135 report show $240?](https://github.com/lokesh-lab1/revenue-reconciliation) | Aggregate charges and refunds before joining | Removed $105 in double counting and checked 100 additional cases |
| [Why is a daily sales lookup slow?](https://github.com/lokesh-lab1/sql-plan-lab) | Compare four query plans on 300,003 rows | Verified identical totals across 16 SQLite test cases |
| [Can a late event restore a cancelled order?](https://github.com/lokesh-lab1/snowflake-order-cdc) | Keep a versioned deletion marker | The active total holds at $15 across retries in the local model |

All three projects use synthetic data. Each includes SQL and a Python check you can run locally. The Snowflake worksheet is included for warehouse testing.

[SQL query services on Fiverr](https://www.fiverr.com/s/Ned31aG)
