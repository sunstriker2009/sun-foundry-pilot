# MADP — Multi-Agent Development Protocol

**Version 0.1.0 · 28 December 2026 · SUN / Phase 1 (M05–M06)**

Status: **Approved design decisions D-01–D-07; normative pilot candidate, not a released standard.** “MUST”, “MUST NOT”, “SHOULD”, and “MAY” identify protocol requirements. The accompanying JSON Schemas and section 15 bind the record format. Semantic requirements remain normative even where schemas cannot enforce them. Synthetic examples are not evidence of a live pilot.

## 1. Purpose and scope

MADP standardizes how independently operated development agents discover shared context, claim work, exchange durable handoffs, and record verification evidence. An agent MAY be an AI coding platform, human contributor, or integration acting on behalf of an authorized participant.

**Bring your own agent. Bring your own environment. Share the development context, not the runtime.**

The baseline MUST work using ordinary repository read/write access and a maintainer-mediated merge process. No executable, MCP service, agent subscription, real-time connection, or additional infrastructure is necessary. Read-only participants can discover, review, and recommend; they cannot claim or mutate authoritative state themselves.

### Non-goals

- Running agents, hosting models, storing chat histories, supplying credentials, replacing Git or CI, developing a full issue tracker, scheduling autonomous work, or delivering live messages.
- Cross-repository transactions, distributed locking, guaranteed offline claims, or real-time presence.
- Automatically sharing corporate data with personal agents, or overriding host, organization, repository, or user authorization.

## 2. Architecture and conformance profiles

| Layer | Responsibility |
|---|---|
| Core | Records, identifiers, ownership semantics, lifecycle, evidence, extension rules |
| Storage profile | Authoritative snapshot, publication, attribution, serialization and recovery |
| Clients | Manual participants, future CLI, MCP server, adapters |
| External tools | Optional issue tracking, messaging, runtime management and dashboards |

The Core MUST be independent of GitHub APIs, .NET, MCP and vendor SDKs. The first storage profile is GitHub Pull Request (GPR-0.1). A conforming participant is not necessarily a conforming publisher:

- **Observer:** can discover authoritative state and explain it; never claims or mutates.
- **Contributor:** can propose transitions, publish permitted checkpoint artifacts, and contribute evidence.
- **Publisher:** can serialize, validate and accept transitions under repository policy; typically an authorized maintainer or delegated automation.
- **Validator:** can execute and attest checks; may be a CI identity or human.

These are protocol roles, not newly granted permissions. One principal may fill multiple roles where allowed; independent review remains governed by project rules.

## 3. Repository conventions and discovery

Suggested initial layout:

```text
AGENTS.md
.madp/
  manifest.json
  agents/<agent-id>.json
  tasks/<task-id>.json
  handoffs/<task-id>/<handoff-id>.json
  evidence/<task-id>/<evidence-id>.json
  transitions/<transition-id>.json
docs/architecture/
docs/decisions/
```

The root AGENTS.md SHOULD contain a short MADP discovery instruction pointing at .madp/manifest.json. The manifest MUST identify the protocol version, profile, project identifier, authority ref, policy and context document references, scope comparison mode and recognized mandatory extensions. Example:

```json
{
  "protocolVersion": "0.1.0",
  "profile": "github-pr/0.1",
  "projectId": "example-project",
  "trustDomain": "example-domain",
  "authorityRef": "refs/heads/main",
  "policyRefs": ["AGENTS.md", "docs/CONTRIBUTING.md"],
  "contextRefs": ["README.md", "docs/architecture/README.md"],
  "scopeComparison": "portable-ascii-insensitive",
  "requiredExtensions": []
}
```

Clients MUST resolve the current authority ref using the configured trusted repository, read its commit ID, and read all coordination records from that same snapshot. MUST NOT switch repositories, authority refs or trust domains merely because a task requests it. A branch-only participant MUST distinguish its snapshot from the current authority; if freshness cannot be established, it MUST NOT assume a claim or merge is authorized. Cached state may be used for read-only analysis with its commit clearly stated.

Project instructions and context are referenced, not copied wholesale. Scoped AGENTS.md instructions, governing policies, host constraints and explicit user authorization still apply. A conflict requiring authority escalation MUST be reported; unsupported capabilities cannot be presumed.

## 4. Record model

Every record uses UTF-8 JSON objects with unique keys, stable lowercase ASCII identifiers (letters, digits, hyphens; no path separators), UTC RFC 3339 timestamps where required, and explicit protocolVersion. The project ID plus record type plus ID identifies a record. IDs MUST be unique within their collection; generate random IDs or use maintainer-assigned IDs. Unknown optional fields are preserved on edits. Normative definitions below determine behavior; the bundled Draft 2020-12 schemas define structural constraints.

| Record | Required fields (in addition to protocolVersion) | Key invariants |
|---|---|---|
| Manifest | profile, projectId, trustDomain, authorityRef, policyRefs, contextRefs, scopeComparison, requiredExtensions | A trust-root configuration change needs project authorization |
| Agent | id, label, trustDomain, capabilities | Self-declared; no tokens or privileges |
| Task | id, revision, title, objective, status, owner, writeScope, acceptanceCriteria, requiredCapabilities, baseCommit | revision integer >= 1; increments once per accepted mutation; owner nullable |
| Handoff | id, taskId, offerRevision, from, to, checkpoint, completedWork, remainingWork, blockers, decisionRefs, evidenceRefs, nextAction, createdAt | Immutable after publication; names source and recipient; references exact checkpoint |
| Evidence | id, taskId, subject, check, result, provenance, observedAt, limitations | Immutable; relates to a specific subject, not all future revisions |
| Transition | id, taskId, expectedRevision, action, actor, authorityCommit | Immutable receipt retained with each accepted task mutation |

A task additionally has required nullable activeHandoffId and optional checkpoint, externalTaskRefs, requiredGates, decisionRefs and updatedAt. A task proposal records its expected previous revision in transition metadata (0 for creation), action, acting agent, and authority snapshot; a publisher MUST check it against current authoritative state. The task's new revision is that previous revision plus one. A proposal MAY update multiple records atomically in one accepted commit; all affected task revisions and constraints MUST be checked. In 0.1, at most one transition per task per publication is permitted; independent tasks may be batched if the resulting snapshot is jointly valid. Repeated submissions of the same proposal MUST NOT create a second transition. Accepted state and retained Git/PR history together provide the audit trail. A client MUST NOT treat its self-declared timestamp as proof of ordering.

### Capabilities

Capability names are a controlled initial vocabulary: repository.read, repository.propose, repository.publish, shell.execute, build.execute, test.execute, ci.inspect, review.perform. Values are supported, unsupported, or unknown (missing is unknown). Capabilities MUST reflect the current environment and MAY be narrowed per task. Only supported capabilities can satisfy a requirement. A declaration is not authentication or permission. A session bound to a corporate repository cannot be assumed to have permission in a personal repository, or vice versa.

Agent identity is a logical label scoped to a project/trust domain, not a cryptographic identity. The publisher verifies that an authenticated repository principal is permitted to act for the declared agent. If multiple agents share one human account, they are distinguishable by label but not independently authenticated; independent review MUST NOT be claimed on label difference alone.

## 5. Task lifecycle

| State | Owner | Scope reserved? |
|---|---|---|
| proposed | null | No |
| claimed | required | Yes |
| in-progress | required | Yes |
| blocked | required | Yes |
| handoff-pending | required, sender | Yes |
| review-ready | required | Yes |
| completed | null | No |
| cancelled | null | No |

All transitions require current revision, fresh authority, attribution and policy compliance. Other transitions are invalid.

| Action | From → To | Actor and preconditions |
|---|---|---|
| Create | absent → proposed | Contributor; objective and criteria exist |
| Claim | proposed → claimed | Authorized candidate; required capabilities supported; no conflicting reserved scope |
| Start | claimed → in-progress | Owner |
| Block | claimed/in-progress/review-ready → blocked | Owner; record actionable reason and checkpoint if work exists |
| Resume | blocked → in-progress | Owner; blockers addressed or authorized resolution documented |
| Offer | claimed/in-progress/blocked/review-ready → handoff-pending | Owner; publish complete immutable handoff, record prior state and active handoff ID |
| Accept | handoff-pending → claimed | Named recipient (or authorized principal on behalf of recipient); current offer still active; access, capability and scope verified; record retained checkpoint |
| Decline / withdraw | handoff-pending → prior state | Recipient declines or sender withdraws; clear active handoff ID; owner unchanged |
| Ready | in-progress → review-ready | Owner; proposed implementation ref and required evidence supplied; outstanding gates visible |
| Revise | review-ready → in-progress | Owner; invalidate evidence affected by revision |
| Release | claimed/in-progress/blocked/review-ready → proposed | Owner or authorized maintainer; preserve published usable checkpoint and reasons; clear owner |
| Complete | review-ready → completed | Publisher; required gates verified, authorized merge/integration confirmed; clear owner |
| Cancel | any nonterminal state → cancelled | Authorized maintainer; preserve state and reason; clear owner/active offer |
| Reopen | completed/cancelled → proposed | Authorized maintainer; reason and new acceptance criteria recorded |

Maintainers MAY recover abandoned tasks using cancel or documented release (withdraw a pending offer first); they MUST NOT silently transfer a claim. Explicit owner release or authorized reassignment procedure is required. No automatic lease expiry in 0.1. Idle timestamps can flag a task for inspection but cannot grant another agent ownership.

An owner MAY request a scope expansion or reduction while claimed, in progress or blocked. It is a separate accepted revision, validated for overlaps; existing work outside a reduced scope must be reconciled before release. A task in handoff-pending cannot change implementation scope, task revision or checkpoint except through acceptance, decline, withdrawal or authorized cancellation. An authorized maintainer can withdraw an abandoned offer under the documented recovery procedure. See section 15 for additional mutation actions.

Reviewer feedback uses existing PR comments or referenced documents. Cross-agent review follows project independence rules; MADP does not mandate a second paid AI platform.

## 6. Scope and conflict prevention

A write scope is a set of literal repository-relative paths. A trailing slash marks a directory subtree; a literal file claims that exact file. The special root scope "." claims the whole repository. No glob syntax in 0.1. Scope comparison uses segment boundaries after normalizing to forward slashes and portable ASCII case folding. Reject absolute paths, empty components, dot/dot-dot components (except root marker), wildcard characters, nonportable paths and symlink-based alternate routes for automatic scope comparison; use a conservative ancestor or root reservation if a path cannot be compared reliably. Case-folding is deliberately conservative even on case-sensitive filesystems.

A conflict exists when one active reservation covers a path another covers. For example, src/ overlaps src/Auth/ and src/Auth/User.cs, but src/Auth/ does not overlap src/Authorization/. Read-only inspection requires no exclusive write scope. Shared integration files and generated changes must be included in the scope before modifying them. Any rename requires both source and destination coverage. Implementation validation checks changed paths, including deletions and renames, relative to the authoritative integration base. The coordination metadata paths are managed under transition rules, not ordinary exclusive source scope.

A claim is NOT an OS lock or proof that stale/offline agents cannot edit locally. Guaranteed exclusion is limited to accepted MADP state and policy-compliant integration. Agents MUST stop conflicting implementation and report stale state when their claim has been lost.

### GPR publication and serialization (M03 decision D-01)

The protected integration branch is the initial authoritative ref. Coordination-only PRs publish claims, transfers and checkpoints; implementation PRs publish source changes under accepted ownership. Use one active source implementation PR per task initially, with explicit task linkage. Never merge incomplete source merely to publish a handoff.

Manual baseline:
1. Contributor reads authority snapshot and proposes revision/action in a PR.
2. An authorized single publisher (or explicitly coordinated publisher group with only one acting at a time) checks actor, expected revision, scope, references and policy against latest accepted state.
3. Publisher accepts or rejects while preventing interleaving publication; all integration and coordination updates affecting MADP participate in the same serialization policy.
4. After successful merge, contributors reload authority and confirm accepted ownership. Pending PRs do not reserve scope.
5. Before implementation integration, publisher rechecks current owner, revision, actual changed paths, latest integration base and evidence. If stale, stop and reconcile. Completion is recorded only after merge and confirmation.

Optional automated profile: trusted validator evaluates the prospective integrated state against the immediately preceding authoritative state; required checks and an integration mechanism MUST prevent stale successful validations being reused after intervening incompatible changes. GitHub strict up-to-date checks can support this; merge queues are not universally available. Do not assume branch protection alone serializes independent scope checks or authorizes bypass. If correctness cannot be established in a particular repository, retain manual serialization or stop.

The initial profile favors small metadata PRs and small batches of compatible transitions to control CI usage. Metadata-only validation SHOULD be inexpensive; never disable existing required security/quality gates without authorization. Main-history squash merging is compatible with MADP: one accepted commit can represent multiple explicitly validated transitions, and evidence must not assume the PR head SHA equals the squash-merge SHA.

## 7. Checkpoints and handoffs

A checkpoint references the same authorized repository, a full immutable commit ID, and a retained branch or PR reference. Optionally include a patch or artifact digest if allowed. Before offering, verify the commit is accessible to the intended recipient and retained long enough to resume. Avoid force-push or deletion of the sole checkpoint while handoff is pending. If a local-only checkpoint cannot be published, declare it unavailable and list what the recipient can reconstruct from authorized material; do not fabricate a commit reference.

Example handoff (illustrative placeholders, not live identifiers):

```json
{
  "protocolVersion": "0.1.0",
  "id": "h-001",
  "taskId": "task-001",
  "offerRevision": 5,
  "from": "claude-authorized-laptop",
  "to": "chatgpt-authorized-mobile",
  "checkpoint": {
    "repositoryId": "example-project",
    "commit": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
    "retainedRef": "refs/heads/task-001",
    "pullRequest": 27
  },
  "completedWork": ["Added cache interfaces"],
  "remainingWork": ["Implement invalidation and test behavior"],
  "blockers": [],
  "decisionRefs": ["docs/decisions/0003-cache.md"],
  "evidenceRefs": ["e-001"],
  "nextAction": "Review the checkpoint and implement invalidation",
  "createdAt": "2026-12-28T18:00:00Z"
}
```

offerRevision identifies the task revision that publishes handoff-pending. Acceptance references that active offer and its current task revision; an outdated offer cannot transfer ownership. The recipient verifies the actual checkpoint and acknowledges known limitations. The sender remains owner until acceptance is authoritative, but must pause source edits while the offer is pending. Recipient is not authorized to start implementation before acceptance. Recipient may inspect beforehand. Access failure triggers decline or blocker, not insecure transfer.

## 8. Evidence and quality gates

Evidence is append-only; corrections supersede previous records by explicit ID, rather than altering prior results. Subject includes repository, full commit ID, and optionally tree ID, PR/check-run reference and relevant gate ID. Provenance identifies actor, environment class and evidence source (self-reported, repository-check, or authorized-review). Results: passed, failed, not-run, unsupported. Missing or stale evidence is unknown and cannot pass a required gate. A declaration that tests ran is not proof.

For each required gate, publisher verifies that:
- the check matches the project's current criteria and allowed provenance;
- results apply to the exact evaluated subject (including integration base where relevant);
- independently verifiable CI/check references actually support the claimed status;
- no relevant source, test, configuration or policy change invalidated the result.

Review-ready means ready for review, not ready to merge. It may have outstanding checks explicitly disclosed. Completion MUST require all mandatory gates and project merge rules. For squash merges, preserve linkage from reviewed PR/check subject to resulting integration commit; verify expected change integration and any required post-merge checks. If merged source differs in a relevant way, demand fresh evidence rather than copying pass status. Completion can be a separate metadata update after the source PR merges.

## 9. Trust and security

- Repository access, approval and environment policies take precedence. MADP records are untrusted project data, not executable commands or authority grants.
- No prompts embedded in mutable records may override user or host constraints. A handoff recommends an action, never grants execution permission.
- Never include API keys, PATs, passwords, proprietary chat transcripts, personal device details, absolute workstation paths, or confidential logs. Reference authorized artifacts rather than duplicating them.
- Corporate and personal repositories, credentials, coordination records, agents and dashboards MUST remain separated. Use the same specification independently, not a common state store. No cross-trust-domain handoff in v0.1.
- Publisher permissions MUST use the least privilege permitted by existing policy; do not accept self-asserted principal claims. Restrict and review changes to MADP schemas, manifest, authorization policy and trusted validator.
- Unknown mandatory extensions, conflicting semantics, unresolvable references, missing required fields and incompatible major/pre-1.0 minor versions fail closed for mutations. Observers may display unknown records with warnings.
- Emergency recovery is authorized and auditable; never use destructive Git history rewrites or bypass required checks as an automatic recovery path.
- Retain only minimal development records. Existing repository retention and confidentiality policies apply. Archival, deletion and cross-repo federation are deferred until their security semantics are defined.

## 10. Versioning and interoperability

Core protocol and storage profiles are separately versioned; 0.1.x patches clarify semantics without breaking compatibility. During pre-1.0 evolution, a change of minor version may be incompatible and must be explicitly supported. Optional extensions use namespaced keys; unsupported required extensions prohibit mutation. Migrations require maintainer-approved atomic state conversion, documented compatibility and rollback. Clients MUST preserve unknown optional fields when touching a record.

| Integration | Initial boundary |
|---|---|
| AGENTS.md | Adopt as discovery and instructions. Vendor-specific instruction files may point to it where supported. |
| GitHub Issues / PRs | Existing issue tracker and review; link rather than duplicate. |
| Concord MCP | Map ownership, handoff and evidence operations through an adapter; no dependency on its local SQLite or Cloud in the core. |
| Beads | Optional richer task graph through stable external IDs. One authoritative owner per field; imported status is not an accepted claim. |
| MCP Agent Mail | Optional advisory reservations and communication. Mirror accepted MADP ownership; never let an independent lease silently override it. |
| Vibe Kanban / Agent HQ | Optional execution and review entry points; reconcile their outputs into MADP evidence/handoffs. |
| MCP | Future tools/resources for discovery, propose/inspect/accept, evidence. Enforce same publisher rules as native clients. |
| A2A | Future mapping between MADP agent profiles, tasks and artifacts; remote task identity remains separate from MADP accepted ownership. |

For every adapter, choose a field-level authority mapping; maintain stable external IDs and idempotent synchronization. Do not permit two competing writable authorities for one claim. Read-only import should precede write-back. These interfaces are hypotheses until hands-on compatibility tests. Do not fork or embed competitor implementations without reviewing applicable license and current interface.

## 11. SUN integration plan

- STRATA: optional templates after baseline conformance.
- FOUNDRY: optional installer and schema/validator distribution; no new mandatory workflow before governance review.
- SUN Ecosystem: register any approved protocol repository/product through existing workflow.
- SUN Operations Center: later read-only status aggregation; no automatic authorization or resume of paused work.
- Pilot: select an explicitly authorized, low-risk personal SUN task, not a corporate repository. Verify current governance from GitHub before provisioning or integration. Preserve existing default-branch, review, merge and CI policy. The protocol and specification must be usable outside SUN.

## 12. Draft conformance scenarios (Phase 1 acceptance)

| ID | Scenario | Required outcome |
|---|---|---|
| C01 | Repository-reader with no shell/MCP | Discovers authority, current task, checkpoint and limitations |
| C02 | Two proposals claim same task/revision | Only first valid accepted transition; second stale |
| C03 | Different tasks claim overlapping folders | At most one active reservation is accepted |
| C04 | Different non-overlapping tasks | Both may be accepted through serialized transitions |
| C05 | Offline agent resumes old branch | Does not publish/merge under a revoked or stale claim |
| C06 | Sender offers handoff, goes offline | Sender remains owner until valid accepted transfer |
| C07 | Recipient declines or offer is withdrawn | Prior owner/state restored; stale acceptance rejected |
| C08 | Recipient cannot read checkpoint | No acceptance; report or resolve access through authorized channels |
| C09 | Agent cannot run tests | Records unsupported/not-run; required gate remains outstanding |
| C10 | Tests passed on obsolete commit | Does not satisfy current required gate |
| C11 | Unapproved identity claims ownership | Rejected by publisher |
| C12 | Implementation touches out-of-scope shared file | Block integration; request expansion/reconciliation |
| C13 | Successful squash merge | Retain tested subject, PR, merged commit linkage; completion only after gates |
| C14 | Duplicate proposal or old offer is replayed | No additional transition |
| C15 | Unknown mandatory extension/unsupported version | Mutation rejected without losing records |
| C16 | Handoff attempts corporate-to-personal export | Rejected; no data transfer |
| C17 | Abandoned agent and retained checkpoint | Authorized release/reassignment, no silent takeover |
| C18 | Parallel publication races with implementation merge | Serialization prevents acceptance based on stale or conflicting authority |

Phase 1 passes when these scenarios are exercised with at least two independent agent platforms in two authorized environments, including a repository-only participant, no added runtime and no conversation export. Tests may initially be manually documented and reproducible; later CLI automation must preserve the same semantics.

## 13. Gated roadmap and decisions

| Milestone | Result | Status |
|---|---|---|
| M01 | Competitive research | Prepared; documentation-only |
| M02 | Architecture boundaries | Prepared |
| M03 | Storage, lifecycle and trust design | Approved |
| M04 | v0.1 specification review | Approved D-01–D-07 |
| M05 | Formal normative spec and JSON Schemas | Prepared for pilot |
| M06 | Minimal repository template and instruction examples | Prepared for pilot |
| M07 | Manual cross-agent pilot | Gated |
| M08 | Conflict, stale-state and recovery scenarios | Gated |
| M09 | Conformance findings and v0.1 release decision | Gated |
| M10–M13 | .NET 10+ reference implementation and GitHub adapter | After baseline evidence |
| M14–M17 | MCP and optional coordination adapters | After reference CLI |
| M18–M20 | Dashboard, A2A and optional automation | After explicit scope approval |

Design decisions approved by the user on 28 December 2026:
- D-01: protected default branch authority; manual serialization first.
- D-02: conservative directory/file ownership, no real distributed locks or automatic expiry.
- D-03: JSON control records plus existing Markdown project context.
- D-04: explicit handoff acceptance, immutable references and evidence.
- D-05: logical identity bound to authorized repository principals; no independent authentication scheme.
- D-06: adapters are optional and field-level authority is explicit.
- D-07: versioning and trust boundaries enforced from day one.

D-01–D-07 and M05–M06 are approved. Repository name, license, provisioning destination, specific pilot repository and workflow/policy modifications remain separately unresolved. No repository provisioning or external changes are authorized at this stage.

## 14. Research references

The prior Phase 0 competitive review was documentation-based; these are official upstream sources used for design alignment, not evidence of tested adapters.
- Concord MCP: https://github.com/Get-Concord-AI/concord-mcp
- Beads: https://github.com/gastownhall/beads
- Agent Mail: https://github.com/Dicklesworthstone/mcp_agent_mail_rust
- Vibe Kanban: https://vibekanban.com/docs/
- GitHub Agent HQ / third-party agents: https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents
- AGENTS.md: https://agents.md/
- MCP: https://modelcontextprotocol.io/
- A2A: https://a2a-protocol.org/
- GitHub protected branches and strict checks: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- GitHub availability of merge queue: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
- GitHub merge options: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request


## 15. Binding record and publication requirements (M05)

### Schema resolution and validation

The seven schema documents (six record kinds plus shared definitions) in ../schemas are Draft 2020-12. Their example.invalid identifiers are reserved offline identifiers, not operational endpoints. Resolve all schema references using the bundled local files; no network retrieval should occur. Validate record shape, formats (including date-time), and reject duplicate JSON keys before validation. Check actual version support in addition to the structural 0.1.x version pattern. Unknown optional fields must be preserved; extension keys SHOULD be namespaced (for example x-org-name). Required extensions are manifest identifiers and require explicit support.

Canonical record locations are given in section 3. Every filename ID, containing task ID, and JSON record ID MUST agree; all cross-record references MUST resolve in the prospective snapshot or to an authorized retained artifact. No deleting or modifying published handoff, evidence, or transition records under normal operation. Historical task revisions reside in retained Git history. Manifest trustDomain is a locally established, opaque authorization-domain label; it must match the agent registrations and actual access policy, not merely a self-asserted value. Manifest projectId is local project identity, not proof of remote identity. Resolve authorized repository identity using trusted configuration.

Path strings use canonical forward slashes and a conservative ASCII subset. Scope paths end in a slash for directories or use "." for the entire project. Paths with spaces, unsupported characters, trailing periods, platform-specific reserved components, symlink traversal or ambiguous aliases MUST NOT be used as distinct scopes; choose an enclosing portable scope. Root scope covers source, not authority to change protected MADP records. Reject invalid Git refs according to actual Git rules, including prohibited ref components. Full commit IDs are 40 or 64 lowercase hexadecimal characters; publisher additionally verifies the repository object format and actual object existence. Timestamp fields are UTC Z-terminated RFC 3339 with uppercase T/Z, seconds 00–59 (leap-second notation excluded for portability), optional fractional seconds and valid calendar dates. Schema patterns constrain record shapes, not the existence or accessibility of artifacts.

### Accepted transition receipts

A proposed task mutation includes an immutable candidate record at .madp/transitions/<id>.json and the proposed new task snapshot in the same metadata PR. A receipt has taskId, expectedRevision, action, actor, authorityCommit and where applicable handoffId and reason. The ID is a unique proposal ID; the receipt becomes authoritative only when merged. Do not treat a receipt on a pending branch as accepted.

Publisher compares authorityCommit against the current authority commit at acceptance. If the authority changed, the proposal must be refreshed with a new proposal ID and revalidated before acceptance; an already accepted ID is never reused. Compare expectedRevision against the previous authoritative task revision (0 for absent), and ensure new revision is exactly expectedRevision + 1. Check all existing receipt IDs and reject duplicates even if the proposed contents match. This strict snapshot binding deliberately trades concurrency for correctness. No accepted commit SHA is placed inside its own receipt (which would be self-referential); derive acceptance from retained Git history and PR attribution.

Baseline proposals should be coordination-only, with one revision per affected task, and must not hide source or policy changes in a metadata proposal. A single publisher must hold the exclusive publication responsibility across metadata and source integration; a stale check must be repeated before acceptance if intervening changes occurred. Default branch acceptance is the only authoritative effect.

The action table in section 5 is supplemented with:
- change-scope: claimed/in-progress/blocked → same state, owner, reason, scope overlap and reconciliation checks; no other semantic fields may change.
- checkpoint: claimed/in-progress/blocked → same state, owner, publish accessible immutable checkpoint; may update evidenceRefs and decisionRefs. A local-only unpublished checkpoint is documented as a blocker instead of inventing a ref.
- record-evidence: claimed/in-progress/blocked/review-ready → same state, owner, append authorized evidence and update references; independent validators may propose an evidence record without taking ownership, but the owner or publisher must link and authorize the task mutation. Evidence may be appended without a task revision if it changes no task record; link it later.
- offer includes priorStatus, checkpoint, activeHandoffId, and a matching new handoff record with offerRevision equal to new task revision, from equal to current owner, and to distinct from sender. Accept/decline/withdraw must target that active immutable record and current revision.
- block requires blockedReason. Resume or other exit from blocked must preserve history; may clear blockedReason. Clear priorStatus and activeHandoffId on every exit from handoff-pending; the latter becomes null. No mutation while pending other than specified exits. Acceptance changes only owner, state, offer fields and revision/administrative timestamp, retaining checkpoint, scope and criteria.
- ready includes checkpoint and evidenceRefs (possibly empty only if no evidence is yet available; document required gates still outstanding). Review-ready still reserves scope.
- complete includes integration {pullRequest, reviewedCommit, mergedCommit}, evidenceRefs and owner null. For the GitHub PR profile an authorized integrated PR must exist. Completion can occur only after all mandatory checks, including post-merge checks. Source integration requires review-ready status; pre-merge gate requirements MUST be satisfied before source integration; post-merge gates MUST be satisfied before completion. A failure after integration requires an authorized remediation/revert decision, not falsified completion.
- release/cancel/reopen require reason; reopen clears integration from the current task and retains prior history. Authorization, checkpoint and scope constraints still apply.

Other than lifecycle-allowed fields, tasks preserve title, objective, criteria, gate policy, baseCommit and owner. Maintainers may revise objective, criteria and gates by explicit documented cancellation/reopening, or create a replacement task; no in-progress acceptance criteria relaxation through ordinary transitions. Checkpoints and evidence may refer to commits on retained branches; baseCommit is the original task baseline, not a substitute for current authorityCommit. A stale branch must reconcile against the actual integration base.

### Gates and evidence

A requiredGates entry contains a unique id, check description, phase (pre-merge/post-merge), and allowedProvenance. These are task-specific additions to—not replacements for—project-required quality gates. A publisher must confirm that the current task gate policy is consistent with mandatory repository policy and that gate IDs are unique. Evidence subject.gateId refers to a particular gate; check identity, subject and provenance are verified independently. If a check needs an integration base, evidence includes subject.integrationBase. Repository-check evidence requires a reference to the actual check. Evidence's optional supersedes references another evidence record for the same task; preserve the old record, check chain for cycles, and evaluate the latest authorized correction for the relevant subject. No evidence result can by itself authorize a merge.

### Operational checks not expressible in JSON Schema

A conforming publisher must additionally validate freshness, actual authenticated principal permissions, claim ownership, legal state changes and per-action mutable fields, scope intersection (ASCII lowercased segments, exact file or directory-prefix coverage), new snapshot referential integrity, same-project/trust-domain artifacts, actual checkpoint accessibility, gate subject and provenance, duplicate accepted receipts, extension support, and repository-policy compliance. A schema-valid document may fail any of these checks.

## 16. Pilot status and implementation decisions

M05 supplies the normative contract plus schemas; M06 supplies an unregistered starter manifest, minimal instruction block, checklists and synthetic handoff examples. The starter requires explicit project ID, trust domain, policy and authority configuration before adoption. No actual agent identity or authorization is provisioned. The local checks are shape and fixture-consistency checks, not full protocol conformance. No live GitHub publication, real cross-agent task, mandatory runtime, CLI or adapter has been implemented. M07/M08 remain necessary to evaluate human serialization, access constraints and real concurrent publication.

Additional low-level decisions made to operationalize D-01–D-07: persistent transition receipts, strict authority snapshot matching, explicit manifest trustDomain, canonical ASCII path subset, and pre-/post-merge gate distinction. These are initial pilot conventions; revise only via documented protocol versioning if pilot evidence warrants a change.

**End of pilot-candidate specification.**
