# OpenSpec Adoption Plan — `statgpt-portal-frontend`

Status: temporary draft for discussion. This is not a current system specification and does not claim that the behaviors listed below have already been verified against the code.

## Goal

Introduce OpenSpec for StatGPT's reusable frontend libraries so agents can change existing behavior based on verified requirements and scenarios, rather than relying only on source-code structure.

This repository contains the `@epam/statgpt-*` libraries and an example portal. Specs here should describe behavior implemented in this repository and goals explicitly in scope for it.

## Principles

- Give this repository its own OpenSpec context: its code history and release cycle require independent configuration, capability specs, and archive.
- Describe observable behavior, contracts, states, and constraints. Do not turn specs into a catalog of every component or a paraphrase of the source code.
- For each capability, identify its code owner, repository-owned contract, and tests. Source paths are navigation aids, not evidence for a requirement.
- Do not remove or replace existing documentation until it has been reconciled and the replacement has been reviewed.

### Mandatory documentation-scope rule for every agent run

Before creating or updating documentation, every agent must inspect the current repository's source, tests, configuration, and explicitly stated goals. Document only behavior implemented in this repository and goals assigned to this repository. Do not infer requirements from, cite, or describe downstream consumers, client deployments, other repositories, or external use cases. Describe a dependency only to the extent needed to state the contract this repository itself implements; do not make claims about the dependency's internals or how it is used elsewhere. If the requested documentation depends on facts outside this scope, mark them as unknown and ask for direction instead of filling the gap with assumptions.

## Phases

### 0. Inventory and define ownership boundaries

1. Record the current stack, applications, published packages, verification commands, and library boundaries using the current `README.md`, `CLAUDE.md`, `package.json`, Nx configuration, source, and tests.
2. For major in-repository flows, create a map: capability → package/public API → in-repository app or example → tests → existing documentation.
3. Classify sources by confidence: verified in current code; product intent requiring confirmation; draft or potentially outdated design.

### 1. Establish the OpenSpec foundation

1. Add `openspec/config.yaml` with the repository purpose, stack, key packages, verification paths, and artifact rules.
2. Agree on capability-spec conventions: `Purpose`, requirements using `SHALL`/`MUST`, `WHEN/THEN` scenarios, and references to current implementation and tests.
3. Confirm the OpenSpec CLI version and supported validation commands from its documentation; do not encode unverified flags.
4. After the context is agreed, update the active agent instructions. First check `CLAUDE.md` and any local `AGENTS.md`; do not replace existing instructions wholesale.

### 2. Pilot migration: filters and multi-dataset behavior

This is the preferred first retrospective migration. `specs/system/filters/` already contains the domain model, load/restore sequences, shared filters, constraints, grid behavior, attachments, downloads, and gotchas.

1. Compare the existing documents with source and tests; identify stale details, unknown behavior, and contradictions.
2. Split the material into a small number of maintainable capabilities (for example: filter state and persistence; multi-dataset filter merging; constraints and result updates; data presentation/export). Choose the final boundaries based on the code.
3. Write requirements and scenarios only for verified current behavior. Do not treat line numbers as durable references.
4. Keep the existing `specs/system/filters` material available until review, then decide whether to archive it, reduce it to a short index, or retain it as a detailed technical reference.

### 3. Expand coverage by user flow and risk

After the pilot, add coverage in small change sets:

1. dataset selection and SDMX metadata retrieval;
2. query-result presentation, tables, and charts;
3. conversation lifecycle and streaming UI;
4. attachments, Python/data attachments, and error handling;
5. data downloads and conversation sharing;
6. public APIs and key library contracts (`conversation-view`, `conversation-list`, `sdmx-toolkit`, `dial-toolkit`, `download-panel`, `share-conversation`, and `ui-components`).

Do not create a capability for every library by default. Start with independently meaningful user behavior or an important contract boundary.

### 4. Keep specs current

1. For behavior changes covered by an existing capability, require a delta spec in the change artifacts; after implementation, apply it to the main spec and archive the change.
2. Start with manual review. Then add OpenSpec validation and, if useful, advisory checks for source paths or translations referenced by specs.
3. Make conformance checks blocking only after several iterations and agreement on their accuracy and maintenance cost.
4. When a public package API changes, verify alignment between the spec, package README, types/exports, and tests.

## Source material and caveats

- `specs/system/filters/` is the main candidate for the first migration; use it as input, then verify against current code.
- `specs/changes/` contains older design notes. Establish whether each idea was implemented, and how, before turning it into a current requirement.
- `StatGPT/documentation/statgpt/tools.md` can provide domain terminology and user-visible query outcomes, but is not a UI or library API contract.
- Documents about harmonization, dataset versions, and dataset changes may describe backend behavior or proposals. Bring only frontend-owned behavior confirmed in the implementation into frontend specs.
- Internal StatGPT documentation is useful context, but do not copy confidential client details, queries, configuration, or secrets into this public repository.

## Adoption exit criteria

- The repository has its own OpenSpec configuration and agent instructions.
- The pilot capability describes verified scenarios, links to implementation and related tests, and has passed review and OpenSpec validation.
- The team has agreed how future delta specs update current capabilities and when changes are archived.
- Existing documentation has not been removed without an agreed replacement, and public specs contain no sensitive client data.
