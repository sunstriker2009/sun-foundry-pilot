# M07–M08 conformance plan (not executed)

For a live pilot, choose an authorized personal project, retain existing policy, select two independent agents with different capabilities (one repository-only), and use one authorized publisher. Capture observed input authority commit, actual PR/receipt, expected and actual outcome, agent/validator, date, and limitations for each case. Never use synthetic commits as live evidence.

| Case | Exercise | Expected outcome | Status |
|---|---|---|---|
| C01 | Read manifest/task/handoff with repository-only agent | Discovers same authoritative snapshot without runtime | Pending live |
| C02 | Two claims for same revision | First accepted; second stale | Pending live |
| C03 | Two tasks overlapping directory scope | Second overlapping claim rejected | Pending live |
| C04 | Disjoint claims | Both accepted through refreshed serialized updates | Pending live |
| C05 | Resume stale branch after release | No integration using revoked claim | Pending live |
| C06 | Offer and sender goes offline | Owner retained until accepted transfer | Pending live |
| C07 | Decline, withdraw and replay prior offer | Owner/previous status preserved; replay rejected | Pending live |
| C08 | Deny checkpoint access in a permitted test | Receiver cannot accept | Pending live |
| C09 | Repository-only agent cannot execute tests | Unsupported/not-run recorded; gate remains outstanding | Pending live |
| C10 | Evidence from obsolete commit | Does not pass current gate | Pending live |
| C11 | Propose from principal not entitled to agent identity | Rejected | Pending live |
| C12 | Add shared file outside scope | Reject implementation integration | Pending live |
| C13 | Squash source PR and record completion | Reviewed and merged SHA linkage, required gates fulfilled | Pending live |
| C14 | Replay accepted transition ID | No additional mutation | Pending live |
| C15 | Unsupported extension or version | Mutations fail closed; records preserved | Pending live |
| C16 | Simulate unauthorized cross-domain proposal without transferring actual data | Reject proposal | Pending live |
| C17 | Agent abandons accessible checkpoint | Authorized release, retained history, no silent transfer | Pending live |
| C18 | Race metadata and source publications | Serialized validation prevents use of stale authority | Pending live |

M07 aims to demonstrate normal end-to-end handoff and validation. M08 evaluates conflict and recovery cases. M09 release decision needs actual results, documented limitations and approval; local structural validation is not a substitute.
