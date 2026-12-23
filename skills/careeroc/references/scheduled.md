# Scheduled work

The host supplies scheduling; this reference defines run responsibilities.
Select one mode per invocation and read only its source policy and relevant state.
If the eligibility audit is overdue, also apply the queue audit rules for eligibility in this invocation, within the host’s permissions and private review policy.
In inventory mode, leave newly eligible roles for the next discovery or retry run to stage.
Do not create or alter a schedule as a side effect of using this skill.

## Boot and telemetry

Use a stable run ID, an attempt ID, a UTC start time, and the profile, preference, policy, and source-registry versions.
Check the selected workspace's audit, source freshness, cached resume facts, and policy changes before relying on cached decisions.
Reload changed authoritative rules and report policy drift.
Check the private profile against the current resume inventory, start-date constraints, submission permissions and definitions of experience metrics.
If they disagree, flag the conflict and hold affected decisions until the user resolves it.
Reuse existing validated helpers instead of recreating pipeline mechanics in an agent prompt.

Record one idempotent telemetry event for each logical run, updating it when a retry resumes that run.
Keep measured zeroes distinct from unavailable counts.
Report source scope, attempts, verified/eligible/staged/delivered counts, pending state, duration, and concrete blockers.
Keep one durable run report; update summary history only for a material result, changed blocker, or policy change.
Do not preload whole ledgers, browsing history, resumes, or unrelated dated reports when targeted identity queries suffice.

Return `success`, `partial`, `blocked`, or `failed` according to actual completion.
A complete strict-gate search with no eligible jobs can succeed.
A missing completion record, interrupted publisher, or failed telemetry must not be reported as a complete successful run.

## Inventory

Fetch only the declared source registry and bounded scope.
Budget each source family separately; one slow or deeply paginated family can otherwise use up a shared budget.
Preserve raw observations, parser versions, source health, and complete/partial results.
Validate the published snapshot's version, hash, and expected source families.
If coverage is incomplete, publish only a clearly marked partial view when the configured pipeline permits it.
Do not stage personal recommendations or write personal outcomes in inventory mode.

## Login interruptions

In inventory and discovery, count consecutive login walls per source across distinct scheduled rounds.
Retries within a round count once and a successful fetch resets the count.
On the second and each later consecutive blocked round, use an already authorized session refresh if available and verify that the source returns the expected postings page.
Report a failed refresh in the same round even if the verification fetch succeeds, stating whether coverage recovered.
If access still fails or requires user intervention, report the affected source, lost coverage and required action that round, even in quiet mode.
Keep coverage incomplete until a verified fetch succeeds.
Never bypass a challenge or handle sign-in outside the host's permissions.

## Discovery

Query a fresh shared inventory before repeating source enumeration.
Refresh profile or resume evidence only when its version is stale.
Apply confirmed eligibility, location, role, industry, seniority, and quality gates, then check relevant recommendation, pending, and application identities.
When a verified posting otherwise qualifies but personal eligibility is unknown, create or update one private review entry by job identity before staging.
Store the missing fact, preserve the first entry time and withhold the role from delivery.
Use private opened-link history only when the user has enabled that signal; do not expose unrelated history.
Use configured verification budgets and official ATS endpoints or permitted page tools.
Probe a failing access path once when useful rather than spending the entire budget on repeated empty pages.
Preserve transient failures for retry without draining the whole backlog during discovery.
Stage accepted assessments in one short owned write interval, then validate state.
Discovery does not edit the user's delivery destination or claim delivery.

## Retry

Claim only due identities within configured run/day budgets and reclaim expired claims using the backend's ownership rules.
Recheck current history, pending decisions, source state, profile, and exclusions before repeating verification.
Record methods, distinct attempts, failure reasons, next retry, and expiry.
Finalize source availability and personal eligibility separately.
Use the same review entry rule as discovery when verification succeeds but personal eligibility stays uncertain.
Stage newly qualifying roles through the same normal staging path.
Keep failed or expired verification as unverified, not a permanent delivered recommendation or invented closure.
Release claims and locks on every exit path and report unresolved counts.

## Publisher

Require authorized publication and a configured delivery or spreadsheet adapter.
Prepare an immutable snapshot of pending decisions and check current annual history before reserving delivery.
Skip loading the delivery adapter when there is no work or it has recently failed to load.
Load the selected adapter with no root lock held and honor its bounded retry policy.
Inspect the destination, preserve protected user fields, publish by stable identity, and verify complete record readback.
For a spreadsheet, preserve its tables, formatting, validation, and protected sheets.
If the configured adapter fails to load, stop instead of switching to an unverified substitute.
Reconcile only verified publication; preserve pending records and acknowledgment-unknown results for recovery.
Publication authorizes recommendation delivery, not employer submission.

## Queue audit

Read and validate the requested queue and its writer contract.
If a required adapter cannot load, stop before mutation and report unavailable counts.
Reconcile only source closure, explicit user outcomes, and history evidence supported by the current policy.
Do not recreate sheets or records the user removed.
Repairs and row removal require their own authorization, stable-identity checks, backups, and readback.

For unresolved eligibility, default to `needs_eligibility_review` and withhold the recommendation.
Record the missing fact and original entry time separately from posting verification retries.
Unless the user specifies a different review policy, audit at least daily and catch up on the next scheduled run after a missed audit.
Apply these rules in order.

1. Resolve entries with new evidence or a user decision through the normal eligibility checks.
2. At seven days or later, send each outstanding question once in a batch, one line per job.
   Record successful delivery and keep newly batched questions open until at least 24 hours.
3. At fourteen days or later, expire only unresolved recommendations whose questions were delivered at least 24 hours earlier.
   Preserve the record and its unknown eligibility.

Retries never restart the clock.
Expiry does not close the posting, mark an application or consume annual delivery history.

## Market report

Use versioned job observations over the requested window and declare source coverage.
Report active/new/removed postings, occupation/skill/location mix, and supported hiring changes.
Posting counts measure observed labor demand, not completed hires or headcount.
Keep layoffs as a separately sourced event stream.
Reuse the configured reporting runtime and verify requested Markdown, images, or snapshots without mutating source data.

## Efficiency report

Summarize run statuses, blockers, verification failures, staging/delivery rates, duration, and runs with missing telemetry.
Missing records are instrumentation gaps, not zero activity.
Do not change cadence or broaden crawling from one weak run without the user's direction.

## Evidence review

Aggregate only durable JD and assessment evidence for the requested period.
Identify recurring strengths or gaps across relevant roles and preserve population and coverage limits.
Propose resume or strategy improvements without modifying resumes or application records unless separately requested.
