# Agent Instructions

Read `CLAUDE.md` for the repository architecture, commands, and development conventions.

## Documentation scope (mandatory for every agent run)

Before creating or updating documentation, inspect this repository's source, tests,
configuration, and explicitly stated goals. Document only behavior implemented in this
repository and goals assigned to it. Do not infer, cite, or describe downstream consumers,
client deployments, other repositories, or external use cases. Describe dependencies only at
the boundary implemented here; do not make claims about dependency internals or usage
elsewhere. Main specs describe verified current behavior; unimplemented goals belong in a
change proposal. If facts outside this scope are required, mark them unknown and ask for
direction rather than assuming.

## OpenSpec

- Use `openspec/specs/` for verified current behavior that has been migrated.
- Use OpenSpec change artifacts for proposed or in-progress behavior; do not present unimplemented
  goals as current behavior.
- Validate changed specs with `openspec validate --specs --strict`.
- Check the migration ledger in `specs/system/filters/README.md` before editing filter behavior.
- For unmigrated behavior, follow `.claude/rules/spec-conventions.md` and the relevant
  `specs/system/` index.
