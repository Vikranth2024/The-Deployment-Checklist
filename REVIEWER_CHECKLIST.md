# Reviewer Checklist — The Deployment Checklist

## Structure Verification
- [ ] All 12 rows present in the table
- [ ] No row has empty Status column
- [ ] No row has empty Evidence column
- [ ] Header block filled in (application, platform, live URL, date, engineer)
- [ ] Live URL is actually working (try loading it)

## Evidence Quality (check each item)
- [ ] Item 01: Screenshot filename exists in /screenshots/ folder in the PR
- [ ] Item 02: Build output pasted or screenshotted — shows final line with bundle size
- [ ] Item 03: GitHub Actions URL or screenshot — not just "green"
- [ ] Item 04: Log line from deploy showing migration output — not just "migrations ran"
- [ ] Item 05: Network tab screenshot showing 200 responses with no CORS error
- [ ] Item 06: Platform env var value or network call URL showing production domain
- [ ] Item 07: Screenshot shows production URL in browser address bar
- [ ] Item 08: curl output showing JSON response with status: "ok"
- [ ] Item 09: Terminal showing git log commands with zero results
- [ ] Item 10: .env.example file link or contents shown
- [ ] Item 11: package.json engines field AND platform Node version shown
- [ ] Item 12: Docker build output OR valid SKIP justification

## FAIL and SKIP Items
- [ ] Every FAIL has a specific follow-up task in Follow-up Tasks section
- [ ] Every SKIP has a written justification in Skip Justifications section
- [ ] FAIL follow-up tasks are specific — not "fix CORS" but "set CORS_ORIGIN env var to production frontend URL on Render"

## Health Endpoint
- [ ] GET /health exists and returns { status: "ok" } at live URL
- [ ] If student added the health endpoint as part of checklist work — bonus recognition

## Common Issues
- Screenshots folder present but wrong filenames in table (case mismatch)
- Item 09 git log command never run — student says "I checked" without terminal output
- Item 03 CI SKIP when a GitHub Actions workflow already exists in the repo
- Item 12 FAIL when no Dockerfile exists (should be SKIP with justification)
- Live URL is a Render free-tier URL that goes to sleep — may need a moment to wake
