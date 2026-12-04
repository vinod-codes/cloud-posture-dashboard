# Cloud Posture Dashboard — Proposed features, prioritisation, and success metrics

## Proposed features

1. **One dashboard across all accounts.** Every misconfiguration from
   every connected cloud account in one list, with counts by severity
   (Critical, High, Medium, Low) at the top. The worst risk is visible
   the moment the page opens.
2. **Filters that actually narrow the work.** Filter by severity,
   account, service (S3, IAM, EC2, RDS) and status (New, Assigned,
   Fixing, Verified). A team that owns one account sees only its own
   findings.
3. **Plain-language finding detail.** Every finding explains, in one
   short paragraph, what is wrong and why it matters — then shows the
   evidence (resource name, first seen, last seen) and a short list of
   fix steps. No raw JSON on the main view.
4. **One-click triage.** A finding becomes a task: assign it to a person
   or team, with a priority set by the system and a status that moves
   New → Assigned → Fixing → Verified.
5. **Fix verification by re-scan.** When a fix is marked done, the
   dashboard re-checks the account. "Fixed" is proven, not assumed.
   If the problem is still there, the finding reopens by itself.
6. **Weekly posture summary.** What got fixed, what is still open,
   what is new, and whether the total is going up or down — so a
   manager can answer "are we getting safer?" with numbers.

## Prioritisation — and why

The order is: **severity × blast radius first.**

- **First: the overview and the severity order (features 1 and 2).**
  The dashboard's whole job is to make the worst risk visible and get
  it fixed. A critical finding on a production account with public
  access beats fifty low findings on a dev account, every time. If the
  list is not ordered this way, the dashboard is just a prettier pile
  of noise.
- **Second: triage and fix verification (features 4 and 5).** A list
  nobody acts on is worthless. Assigning a task takes seconds, and the
  re-scan is what stops "fixed" from being a guess. These two turn the
  dashboard from a report into a workflow.
- **Third: plain-language detail (feature 3).** It matters because the
  person reading the finding is often not the person who fixes it. But
  it comes after triage, because a clear task with a rough description
  still gets fixed, while a beautiful description with no owner does
  not.
- **Last: the weekly summary (feature 6).** Managers need it, but it
  only works once the underlying data is real — findings being fixed
  and verified. A summary built on an untrusted list would mislead.

What I deliberately left out for now: automatic fixing. It sounds good,
but auto-changing a production account is risky, and it needs far more
testing than a first version allows. The dashboard should recommend the
fix and prove it worked, not apply it by itself.

## Success metrics

1. **Critical findings fixed within 7 days.** The share of Critical
   misconfigurations that reach "Verified" within a week of being found.
   Target: 90% or more.
2. **Mean time to remediate (MTTR) for High severity.** Average days
   from "found" to "verified fixed". If this number falls month over
   month, the workflow is working.
3. **Account coverage.** The share of the company's cloud accounts
   connected to the dashboard. A finding in an account we do not scan
   is a finding we will never see.
4. **Repeat rate.** The share of fixed findings that come back within
   30 days. A high repeat rate means the fix was wrong or temporary,
   and the fix steps need to change.
5. **Weekly active use.** Whether the security team opens the dashboard
   and moves findings forward every week. A dashboard nobody opens
   cannot make anything safer.
