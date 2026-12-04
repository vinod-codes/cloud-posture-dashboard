# Cloud Posture Dashboard — Problem statement and user persona

## The problem

A company rarely runs one cloud account. It runs many — one per team, per
environment, per project. Each account collects its own misconfigurations:
an S3 bucket left open to the public, a security group open to the whole
internet, an IAM user with permissions nobody uses any more, a database
without encryption, a root account without MFA.

Today a security engineer checks these accounts one by one, in different
consoles, through long lists of findings. Three things go wrong:

1. **The worst risk is not visible first.** A critical finding on a
   production account sits in the same long list as fifty low findings on
   a dev account.
2. **There is no shared to-do list.** Nobody can see what is new, what is
   being fixed, and what has been sitting open for weeks.
3. **Findings are written for machines, not people.** A raw policy
   document does not tell an engineer what is actually wrong or what to
   do about it.

So real risks stay open for weeks while the team drowns in noise.

## The user

**Priya — cloud security engineer at a mid-size company.**

- She looks after 12 AWS accounts: dev, staging and production across
  three teams.
- Every morning she checks what changed overnight. She needs to know in
  five minutes: what is broken, how bad is it, and what should she fix
  first.
- She is not a developer. She needs plain language, not raw JSON.
- She does not fix things herself. She hands a clear task to the platform
  team, so she needs to give them a task they can act on, not a
  screenshot.
- Her manager asks one question every week: "Are we getting safer?"
  She needs an answer with numbers, not a feeling.

## What the dashboard does

One place to see every misconfiguration across every account, ordered by
what matters most, with a clear path from "found it" to "fixed and
verified". Three screens:

1. **Overview** — every finding, worst first, with filters.
2. **Finding detail** — one finding in plain language, with evidence and
   fix steps.
3. **Triage** — the finding becomes a task: assigned, tracked, and
   verified fixed.

## Note on the numbers

All counts, account names and finding examples in the wireframes are
example data made up for design purposes. They are not real findings
from any company.
