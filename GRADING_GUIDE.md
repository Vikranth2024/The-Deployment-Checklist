# Grading Guide — The Deployment Checklist

## Core Gaps Students Must Resolve
To pass the checklist, students must address the following three "sabotaged" gaps in the starter project:

| Item | Requirement Missing in Starter | Solution (The Fix) |
| :--- | :--- | :--- |
| **05** | CORS Policy | `CORS_ORIGIN` environment variable is not set. Students must set this on their deployment platform to allow requests from the production frontend URL. |
| **08** | Health Check Router | `/health` route is missing from the API. Students must create `backend/routes/health.js` and register it in `index.js`. |
| **11** | Engines Field | `engines` field is missing from `package.json`. Students must add it to pin the Node.js version to `>=18.0.0`. |

## Evidence Standards for Hard-to-Verify Items

To receive full marks, evidence for these five items must be specific and technical:

1. **Item 02 (Local Build):**
   - **Correct Evidence:** Full terminal output ending with generated file list and build time (e.g., `"dist/index.html 0.45 KiB... in 6.2s"`).
   - **Common Fail:** Only saying "it builds" with no screenshot or log output.

2. **Item 04 (Migration Log):**
   - **Correct Evidence:** Log line from the platform's build/deploy log showing `"Applying migration... Database schema is up to date!"`.
   - **Common Fail:** Screenshot of the database dashboard showing tables but not the command output (anyone could have manually created a table without a migration).

3. **Item 08 (Health Endpoint):**
   - **Correct Evidence:** `curl` command or browser view showing a JSON object with `status: "ok"`.
   - **Common Fail:** Screenshot of the API homepage, or a simple "200" status code without the specific JSON structure.

4. **Item 09 (Secret Hygiene):**
   - **Correct Evidence:** Screenshot or copy-paste of `git log --all --oneline -- .env` showing **0 results**. Use of `-S` search logs to prove secrets never leaked is preferred.
   - **Common Fail:** Screenshot showing a `.gitignore` file. (A `.gitignore` only prevents *future* leaks, it doesn't prove secrets weren't previously committed and then retroactively ignored).

5. **Item 11 (Node Version Pinned):**
   - **Correct Evidence:** The `engines` block in a `package.json` file AND a log line from the build server showing the specific Node version being initialized (e.g., `"v18.17.0"`).
   - **Common Fail:** Showing `package.json` without verifying the platform actually picked up that version in the logs.

## Common Reasons for Red Marks
- **Generic Evidence:** Saying "Tested and passed" without a screenshot or log line.
- **Evidence Mismatch:** The URL in a screenshot reveals a development environment (`localhost`) instead of the production site.
- **Incomplete Follow-up:** A `FAIL` item is listed in the table, but the **Follow-up Tasks** section below is empty.
- **Invalid Justification:** Using `SKIP` for an item that is required (like skipping CORS checks because "it worked locally").
