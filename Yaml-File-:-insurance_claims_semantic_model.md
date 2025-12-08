# Cortex Analyst Semantic Model  
**File:** `yaml/insurance_claims_semantic.yaml`

### Purpose – Why This YAML Is the "Insurance Brain"

This single YAML file is the **most important part** of the entire solution.

A normal LLM only sees tables and columns → it makes mistakes on insurance logic.  
This YAML **teaches** Cortex Analyst the exact language and business rules of insurance claims.

Result:  
When you ask “What is the loss ratio for coastal property claims?” → it writes perfect SQL **without hallucination**.

### Key Design Highlights

| Feature                     | What It Does                                                                 | Real Example from File |
|-----------------------------|------------------------------------------------------------------------------|-------------------------|
| **Rich Descriptions**       | Every column has a business explanation                                      | `description: Total coverage limit under the policy` |
| **Synonyms**                | Users can say “premium”, “annual premium”, or “policy cost” — all work       | `synonyms: [premium, annual_premium]` |
| **Sample Values**           | Helps the model understand expected data                                    | `sample_values: [Active, Expired, Cancelled]` |
| **Verified Queries**        | 8 real-world questions with 100% correct SQL — used for onboarding & accuracy | 8 fully tested queries (see below) |
| **Custom Instructions**    | Forces business tone & highlights anomalies                                  | “Highlight unusual patterns such as high denial rates…” |

### The 8 Verified Queries (Gold Standard)

These queries are **pre-tested** and used by Cortex to learn perfect insurance reasoning:

| # | Question (Natural Language)                                      | KPI / Insight |
|---|------------------------------------------------------------------|---------------|
| 1 | Average settlement ratio by claim type in Houston & Dallas last 12 months | Settlement effectiveness |
| 2 | Which customer segments have the highest claim frequency?       | Risk segmentation |
| 3 | Monthly claim trends for auto insurance last 24 months          | Trend analysis |
| 4 | Weather-related property claims from coastal areas last 3 years | Catastrophe exposure |
| 5 | Top 10 adjusters by volume and average settlement ratio         | Adjuster performance |
| 6 | Denied claims by type — are there patterns?                      | Denial analysis |
| 7 | All approved claims over $100k (for document review)            | Large loss gateway |
| 8 | Potential fraud: high claims shortly after policy start         | Early-claim fraud flag |

Each query has:
- `question`: Natural language
- `sql`: 100% correct, production-ready SQL
- `use_as_onboarding_question: true` (for top ones)

### File Location & Usage

```yaml
yaml/insurance_claims_semantic.yaml