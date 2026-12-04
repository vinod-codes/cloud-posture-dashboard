# Cloud Posture Dashboard — Development action items

For discussion with the development team. Ordered by the priority in
the write-up: worst risk visible first, then the workflow, then the
summary.

1. **Build the account connector (read-only).** Connect each AWS account
   with a read-only role so the dashboard can list findings per account
   without any write access. Why first: without it there is no data, and
   read-only keeps the blast radius at zero.
2. **Build the severity scorer as one shared function.** Severity × blast
   radius, used by the overview, the filters and triage alike, so the
   priority is the same everywhere. Why: if three screens compute
   priority three different ways, the team stops trusting the order.
3. **Build the finding detail view with evidence.** Resource name, first
   seen, last seen, and the short fix steps — all from the same finding
   record the overview uses. Why: the engineer must trust the finding
   before handing it to someone to fix.
4. **Build triage: assign, status, and due date.** Status moves
   New → Assigned → Fixing → Verified, with an assignee and a due date
   on each finding. Why: this is what turns the list into work that
   gets done.
5. **Build the re-scan check.** When a fix is marked done, re-check the
   account automatically; reopen the finding if the problem is still
   there. Why: "fixed" must be proven, not assumed — otherwise the
   numbers in the weekly summary are fiction.
6. **Build the filter API (severity, account, service, status).** One
   endpoint the overview and triage both use. Why: a team that owns one
   account should see only its own findings, without loading the whole
   list.
7. **Build the weekly summary job.** A scheduled job that counts fixed,
   open and new findings per week and sends the summary. Why last: it
   only means something once findings are genuinely being fixed and
   verified.

## Out of scope for the first version

- **Automatic fixing.** Recommending a fix is in scope; applying it to
  a production account by itself is not. It needs far more testing.
- **Multi-cloud (Azure, GCP).** Start with AWS, prove the workflow,
  then add the next cloud.
- **Editing a finding by hand.** The evidence view stays read-only so
  no one can hide a finding by changing it.
