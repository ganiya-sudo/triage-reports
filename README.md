# Open-Source Bug Triage & Verification

This repository documents my open-source bug triage work. I reproduce reported issues, collect diagnostic evidence, and validate community fixes on platforms like Supabase. The goal is to demonstrate the systematic troubleshooting and documentation skills required for technical support engineering.

## Triage Reports

### [Issue #51836: SQL Editor Auto-Limit Syntax Error](triage-reports/issue-51836-sql-editor-auto-limit.md)
*   **Status:** Reproduced and Confirmed (Fixed by Supabase Engineering)
*   **Summary:** Reproduced a UI bug where the SQL Editor's auto-limit feature generated invalid SQL syntax when a user manually typed `LIMIT ALL`. Provided environment details and evidence for the engineering fix.

### [Issue #51827: Table Editor Decimal Precision Rounding](triage-reports/issue-51827-table-editor-decimal-precision.md)
*   **Status:** Reproduced and Confirmed (Fixed by Supabase Engineering)
*   **Summary:** Investigated a bug where filtering high-precision decimals returned "0 records" due to JavaScript rounding limits in the Table Editor. Documented the exact decimal values used to reproduce the precision loss.

## Verification & Follow-up
I monitor merged fixes to verify the patches work correctly in production. 
