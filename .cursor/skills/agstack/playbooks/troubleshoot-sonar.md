# Troubleshoot SonarCloud quality gate

Use when a SonarCloud / SonarQube scan failed (usually via CircleCI on a PR).
Host is SonarCloud (`https://sonarcloud.io`, org `mbai`, project keys `mbai_monorepo_<project-dir>`).
This is not a general bug-fix: the defect signal is the quality gate and its annotated issues.

1. Identify the failed analysis.
   Need at least one of: PR number/URL, failing GitHub check name
   (`[mbai_monorepo_<project>] SonarCloud Code Analysis`), or CircleCI
   `core-sonar-completed` job URL.
   Resolve the PR number, head SHA, and affected monorepo project directory.

2. Collect quality-gate failures and issues from GitHub.
   Primary source (no Sonar token required):
   - Check-run summary: failed conditions (e.g. new vulnerabilities, ratings).
   - Check-run annotations: file, line, rule message, Sonar issue URL.
   - Optional: `sonarqubecloud[bot]` PR comment (same summary).
   CircleCI `core-sonar-completed` (`cauldron check-sonar`) only confirms which
   SonarCloud check failed and links the dashboard; it is not the issue list.
   Done when every failed condition and every annotation that must be fixed
   is listed with path and line.

3. Enrich from SonarCloud API only when a valid token is available.
   Validate first: `GET https://sonarcloud.io/api/authentication/validate`
   with `Authorization: Bearer $SONAR_TOKEN` must return `{"valid":true}`.
   Then optionally fetch
   `api/qualitygates/project_status?projectKey=...&pullRequest=...` and
   `api/issues/search?componentKeys=...&pullRequest=...&issueStatuses=OPEN,CONFIRMED`.
   Skip this step when the token is missing or invalid; step 2 is enough to fix.

4. Confirm each finding in the code at the annotated path and line.
   Prefer fixing true positives. Mark false positives only via SonarCloud
   (Won't Fix / Safe) when the team practice allows it — do not silence
   gate-failing issues in code comments unless that is the project convention.

5. Implement the smallest correction that clears the failed gate conditions.
   Avoid unrelated refactoring. Gate-failing security/reliability findings
   outrank style-only annotations that do not fail the gate.

6. Verify the fix against SonarCloud.
   Prefer local rescan without opening a new PR when `SONAR_TOKEN` is valid:
   - In the affected project directory, run that project's `sonarscan.sh`
     (or the project's documented scanner) with the same PR analysis flags
     CI uses: `CIRCLE_BRANCH`, `CIRCLE_PULL_REQUEST` set to the existing PR URL,
     and `SONAR_TOKEN`. Branch-only analysis (`CIRCLE_BRANCH` set,
     `CIRCLE_PULL_REQUEST` unset) is acceptable when no PR exists yet.
   - Confirm the uploaded analysis quality gate is OK (scanner wait flag if
     the project supports it, or SonarCloud API / dashboard for that PR/branch).
   Fallback when the token is invalid or local scan is impractical:
   push the fix to the existing PR branch (or open a PR) so CircleCI re-runs
   Sonar and `core-sonar-completed`. Wait for
   `[mbai_monorepo_<project>] SonarCloud Code Analysis` to succeed.
   Done when the previously failing gate conditions are clear on the new head.

7. Review the changes.
   Check for unnecessary modifications, incomplete fixes, and leftover
   annotations that still fail the gate.

8. Report the failed conditions, root fixes, and verification evidence
   (check-run link or local analysis result).
