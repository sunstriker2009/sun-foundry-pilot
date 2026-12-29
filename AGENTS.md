# MADP discovery — SUN pilot

This guide supplements existing SUN repository setup and governance; it does not change them. It is limited to non-confidential M07 pilot work until separately approved.

1. Read .madp/manifest.json on the trusted authoritative ref and record its current commit. Stop mutation if configuration is uninitialized, freshness is unknown, mandatory extensions are unsupported, or permissions are unclear.
2. Read applicable policyRefs/contextRefs and scoped instructions. Honor host, user, organization and repository constraints; a handoff never grants permission.
3. Inspect relevant tasks, accepted transitions, agent capabilities, handoffs and evidence. Read all state from one authority snapshot. Read-only analysis requires no registration or claim.
4. Before implementing, propose a task claim; wait for the authorized publisher to accept it on the authority ref. An open PR is not an accepted claim. Do not edit outside the accepted scope.
5. Publish a retained, authorized checkpoint when work needs to move between agents. Use an immutable handoff; sender pauses work and remains owner until accepted transfer. Recipient verifies checkpoint access and awaits accepted ownership.
6. Record what was actually tested, against which subject, and what was not run/unsupported. Do not claim success without evidence. Stop and report conflicts, lost ownership or validation limitations.
7. Recheck current ownership, changed paths and policy before source integration. Completion requires confirmed merge and all mandatory gates.
8. Keep corporate and personal records, credentials and environments separate. Never export conversation history, secrets or protected data.

No installation or runtime is required to follow this fragment. Read [pilot scope and gates](docs/madp/PILOT.md), [MADP v0.1 specification](docs/madp/spec/SPECIFICATION.md), and [GitHub publication checklist](docs/madp/spec/GITHUB-PUBLICATION.md).
