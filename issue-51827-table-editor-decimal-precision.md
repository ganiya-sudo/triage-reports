# Issue #51827: Table Editor Decimal Precision Rounding

**Issue Link:** [Supabase Issue #51827](https://github.com/supabase/supabase/issues/51827)
**My Investigation Comment:** [Link to my comment](https://github.com/supabase/supabase/issues/51827#issuecomment-6233371376)
**Environment:** Supabase Hosted Dashboard (Chrome, Windows 11, EU-West region)
**Severity:** Medium (Prevents users from finding specific rows via the UI)
**Status:** Resolved (Fixed by Supabase Engineering)

## 1. Customer Impact
When a user attempts to filter a high-precision decimal number in the Table Editor, the query returns "0 records" even if the data exists. This happens because the UI (JavaScript) rounds the decimal, so the filter searches for the wrong number.

## 2. Reproduction Steps
1. Create a table with a numeric/decimal column.
2. Insert a row with a high-precision value: `0.123456789012345678901`.
3. Open the Table Editor and apply a filter looking for that exact decimal.
4. **Result:** The UI returns 0 records because it rounds the number before sending the request to the database.

## 3. Expected vs. Actual Behavior
*   **Expected:** The Table Editor filter should return the row containing the exact high-precision decimal (`0.123456789012345678901`).
*   **Actual:** The filter returns "0 records" because the JavaScript frontend rounds the decimal before sending the query to the database.

## 4. Investigation & Triage Action
*   **Verification:** I created a test table, inserted the exact decimal, and applied the UI filter. The result returned 0 records, confirming the JavaScript precision loss.
*   **Documentation:** I captured screenshots of the table data and the failing filter result.
*   **Communication:** I posted my findings, including the exact decimal used for testing, in the GitHub issue to help the engineering team reproduce and isolate the frontend rounding bug.

## 5. Evidence & Screenshots
![Screenshot 1 - Table Data](https://github.com/user-attachments/assets/2774b162-4233-42b1-bf45-d7209576beb5)
![Screenshot 2 - Failing Filter](https://github.com/user-attachments/assets/7618c9d1-192b-41d1-8b3c-2e127653d7d3)
![Screenshot 3 - Result Output](https://github.com/user-attachments/assets/e1122532-96d7-4744-aef3-fa562e0d98ea)

## 6. Resolution
*   **Engineering Fix:** The Supabase engineering team acknowledged the issue and merged a fix to handle decimal precision correctly in the Table Editor filters.
*   **Verification:** I will monitor the platform to verify that the patch behaves correctly in production.

## 7. Key Takeaway for Support
**Workaround for affected users:** If a user needs to filter by a high-precision decimal before the fix is fully deployed, advise them to use the SQL Editor to run their query directly against the database, bypassing the UI's JavaScript rounding limits.
