# Spec conventions

## When specs must be updated

Any edit to behavior described in the filter documentation must update its current
authoritative spec in the same change. For behavior listed as migrated in the
`specs/system/filters/README.md` ledger, update the corresponding OpenSpec capability;
otherwise update the relevant legacy spec here. Spec drift is a defect — treat it the same
as a failing test. Do not maintain duplicate normative requirements in both systems.

The relevant spec for a given file is identified by:
1. The "Key files" section at the top of each spec, or
2. The spec table in `specs/system/filters/README.md`

## Scope

`specs/system/filters/` covers the full lifecycle of filters, dataset merging, constraints,
persistence, grids, Python attachment, applied-filters display, and chart attachments.
Read `specs/system/filters/README.md` for the full index and file-to-spec mapping.

## What counts as a spec-impacting change

- Adding, removing, or renaming a function described in a spec
- Changing the shape of a data type described in a spec
- Changing the order or gating of async steps described in a data-flow spec
- Adding a new invariant or gotcha
- Removing a gotcha that was fixed

Minor internal refactors with no externally visible behaviour change do not require
a spec update — but when in doubt, update.

## Line numbers

Line numbers in specs are approximate starting points. Use function and symbol names
for navigation. Update line numbers when you can; do not block a spec update because
you cannot verify every number.

## OpenSpec migration and source of truth

`openspec/specs/` is authoritative for behavior explicitly marked as migrated in the
subsystem's migration ledger. Existing `specs/system/` documents remain authoritative for
unmigrated behavior. Do not require duplicate normative updates to both systems for the same
behavior. During a migration, update the ledger and make the boundary explicit; retain legacy
documents only as technical references for details not yet migrated. `specs/changes/` are design
notes, not evidence of current behavior.

## Documentation scope for every agent run

Document only behavior verified in this repository's current source/tests and goals explicitly
assigned to this repository. Do not infer, cite, or describe downstream consumers, client
deployments, other repositories, or external use cases. Describe dependencies only at the
boundary implemented here. Put unimplemented goals in a change proposal, not in a main spec as
though already delivered; mark out-of-scope facts unknown and ask rather than assuming.
