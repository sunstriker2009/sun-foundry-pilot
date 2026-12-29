# GitHub Pull Request storage profile: manual publisher checklist

A human can perform every required baseline action through accessible repository UI. This checklist assumes the maintainer can serialize both metadata claims and source merges under existing policy. If they cannot, stop. An ordinary PR merge permission is not sufficient by itself.

## Onboarding
- Confirm approved repository, trust domain, protected authority, current governing documents, actual principal-to-agent authorization and required gates.
- Agree on a single acting publisher (or strictly coordinated turn-taking); do not add services or modify policies implicitly.
- Install the starter only after separate authorization.

## Coordination PR
- [ ] Identify current authority commit and current task revision.
- [ ] Verify authenticated PR actor's entitlement to act for the declared agent. Confirm actual capabilities and access, not merely record claims.
- [ ] Check receipt ID has never been accepted and expectedRevision matches actual prior revision. Require the exact authorityCommit and new revision = prior + 1.
- [ ] Verify only valid changed records, no altered historic immutable records or unapproved policy changes.
- [ ] Apply lifecycle/action-specific conditions; verify active offer, scope overlap and reference integrity across prospective snapshot. Validate schemas if available.
- [ ] Serialize validation and publication; if authority changed, reject stale candidate and require refreshed proposal ID. Respect required repository checks.
- [ ] Merge, verify resulting authoritative task and receipt. Advise participating agent to reread authority. No work may start on merely pending claims.

## Source PR
- [ ] Confirm accepted review-ready task, current owner and PR author's authorization; ensure no pending transfer or conflicting claim.
- [ ] Verify changed paths including deletion/rename source and destination, generated outputs and shared files. Block out-of-scope changes.
- [ ] Confirm PR's reviewed commit and relevant integration base, actual checks, gate identity and allowed provenance. Not-run/unsupported/stale results do not pass.
- [ ] Confirm no intervening conflicting authoritative update, required pre-merge checks fulfilled, normal repo approvals and rules followed. Serialize with coordination publication. Merge only authorized implementation.
- [ ] Preserve PR/check subject and current merged commit (squash may differ). Verify required post-merge gates. If implementation differs materially from tested subject require fresh validation.
- [ ] Only then propose complete transition with integration linkage and evidence. Source merge alone cannot complete the task.

## Handoff and recovery
- Sender publishes accessible checkpoint + offer via coordination PR, pauses implementation, retains ownership.
- Recipient reads checkpoint and verifies capabilities/permission; may accept or decline via separate coordination PR. Dismiss old offers once inactive.
- If sender unavailable, maintainer may withdraw abandoned offer with documented reason, then release or cancel under authorized recovery. Preserve accessible checkpoint.
- No automatic expiration, reassignment or policy bypass.

## Audit
Retain PR attribution, receipts and referenced checkpoints until relevant handoffs and validation are resolved. Follow repository data retention and privacy policies. This is a workflow, not a lock service; it cannot prevent unauthorized local edits or an out-of-band merger.
