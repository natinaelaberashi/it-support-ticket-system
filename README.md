# Transaction Processing & Operations Analytics

A portfolio project demonstrating **SQL-based transaction analysis, KPI monitoring, failure-pattern investigation, and operational reporting** using synthetic data.

## Recruiter quick guide

Start with [the SQL queries](sql/analysis.sql), then read [the example findings](insights.md) and inspect [the synthetic dataset](data/transactions.csv). The repository name is retained for compatibility with existing links.

## Business Scenario

An operations team needs to understand transaction volume, approval/decline behavior, failure concentration, and operational patterns.

The project uses SQL to turn transaction records into practical operational insights.

## Key Analysis

- Transaction volume and approval/decline analysis
- Failure-rate and decline-code analysis
- Channel-level performance comparison
- KPI-oriented operational reporting
- Root-cause-oriented investigation
- Management-focused interpretation of findings

## Analysis Workflow

```text
Transaction Data
      ↓
Data Validation
      ↓
Volume & Outcome Analysis
      ↓
Failure / Decline Patterns
      ↓
Channel Comparison
      ↓
Operational Insights
```

## Project Structure

- `data/transactions.csv` — synthetic transaction dataset
- `sql/analysis.sql` — reusable SQL analysis queries
- `insights.md` — example operational findings

## Skills Demonstrated

**SQL:** Aggregation • Filtering • CASE logic • KPI calculations

**Operations:** Transaction monitoring • Exception analysis • Trend analysis • Operational reporting

**Problem Solving:** Pattern identification • Root-cause-oriented investigation • Business interpretation

## Data Integrity

All data is synthetic and created exclusively for portfolio demonstration.

It does not contain employer, customer, payment-card, or confidential information.

## Related Project

Operations Support Dashboard: https://natinaelaberashi.github.io/cloud-desk-it-support/

## Interview Talking Point

The project is intentionally focused on the reasoning behind operational analysis: **what changed, where the problem is concentrated, how to investigate it, and what action the data suggests**.
