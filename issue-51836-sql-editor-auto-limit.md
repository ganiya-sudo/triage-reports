# Issue #51836: SQL Editor Auto-Limit Syntax Error

**Issue Link:** [Supabase Issue #51836](https://github.com/supabase/supabase/issues/51836)
**My Investigation Comment:** [Link to my comment](https://github.com/supabase/supabase/issues/51836#issuecomment-6215042957)
**Environment:** Supabase Hosted Dashboard (Chrome, Windows 11, EU-West region)
**Severity:** Low/Medium (UI bug causing invalid SQL generation; workaround available)
**Status:** Resolved (Fixed by Supabase Engineering)

## 1. Customer Impact
When a user has the "Auto-limit" feature enabled in the SQL Editor (e.g., set to 100 rows), manually typing `LIMIT ALL` or `LIMIT NULL` in their query causes the editor to append a second limit clause. This generates invalid SQL syntax (`select 1 limit all limit 100`), preventing the query from running and confusing the user.

## 2. Reproduction Steps
1. Open the Supabase SQL Editor.
2. Ensure "Auto-limit" is enabled (set to a value like 100).
3. Write a query and manually include `LIMIT ALL` or `LIMIT NULL`.
4. Attempt to run the query.
5. **Result:** The query fails with a syntax error because the editor appends `LIMIT 100` to the end of the manual limit.

## 3. Expected vs. Actual Behavior
*   **Expected:** The SQL Editor should execute the query successfully, either overriding the auto-limit or ignoring it because a manual limit (`LIMIT ALL`) was specified.
*   **Actual:** The editor blindly appends the auto-limit, creating invalid SQL (`limit all limit 100`) and throwing a syntax error.

## 4. Investigation & Triage Action
*   **Verification:** I followed the reproduction steps in my environment (Chrome/Windows 11) and successfully confirmed the syntax error.
*   **Documentation:** I documented the exact environment details and provided the generated invalid SQL to the engineering team in the GitHub issue thread.
*   **Escalation:** Flagged the issue to ensure the frontend team had enough context to trace where the query builder was injecting the auto-limit clause.

## 5. Evidence & Screenshots
![Screenshot 1 - Issue Reproduction](https://github.com/user-attachments/assets/c4fd662c-0c39-4e95-96a4-fb1dddd4c9a5)
![Screenshot 2 - Detailed View](https://github.com/user-attachments/assets/88c162b3-b1eb-457a-8330-b4d8a13a1fbb)
![Screenshot 3 - Error Output](https://github.com/user-attachments/assets/6c659012-f635-4840-bd94-18f12265722c)

## 6. Resolution
*   **Engineering Fix:** The Supabase engineering team acknowledged the issue and merged a code fix to resolve the SQL generation bug. 
*   **Verification:** I will monitor the platform to verify that the patch behaves correctly in production.

## 7. Key Takeaway for Support
**Workaround for affected users:** If users encounter this before the fix propagates, advise them to temporarily disable "Auto-limit" in their SQL Editor settings, or remove the manual `LIMIT ALL`/`LIMIT NULL` clause and rely on the auto-limit feature.
