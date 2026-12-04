# Cloud Posture Dashboard — Video talking points (3 minutes)

Bullet points only — talk in your own words, do not read a script.

- **The problem in one line:** a company runs many cloud accounts, and
  misconfigurations pile up where nobody can see the worst ones first.
- **Who the user is:** Priya, a cloud security engineer looking after
  12 AWS accounts. She needs to know in five minutes what is broken,
  how bad it is, and what to fix first.
- **Screen 1 — Overview:** every finding in one list, worst first.
  Show the severity counts at the top, then the filters, then one row
  of the table. Point out that a critical finding on production beats
  fifty low findings on dev.
- **Screen 2 — Finding detail:** one finding in plain language — what
  is wrong, why it matters, the evidence, and the fix steps. No raw
  JSON on the main view.
- **Screen 3 — Triage:** the finding becomes a task. Assigned, tracked,
  and verified fixed by a re-scan — "fixed" is proven, not assumed.
- **Why this order:** severity × blast radius first, then the workflow
  (triage + verification), then the weekly summary. A list nobody acts
  on is worthless.
- **What I left out on purpose:** automatic fixing — too risky for a
  first version on production accounts.
- **Success looks like:** 90% of critical findings verified fixed
  within 7 days, falling time-to-fix for high severity, and a repeat
  rate that keeps dropping.
- **Close:** one line — the dashboard's job is to make the worst risk
  visible and get it fixed, and everything on the screens serves that.
