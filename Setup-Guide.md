# Setup Guide (5 Minutes)

1. Run `1_tablescript.sql` → creates tables
2. Run data generation notebooks → populates 3,000 claims + 800 customers + 1,500 policies
3. Upload 30 real .txt reports → internal stage
4. Run `insurance_claims_semantic.yaml` → creates Cortex Analyst model ( File: yaml/insurance_claims_semantic.yaml)
5. Run `CREATE CORTEX SEARCH SERVICE` → indexes .txt files
6. Run `CREATE AGENT INSURANCE_CLAIMS_AGENT` → done!

Full SQL scripts in `/sql` folder.