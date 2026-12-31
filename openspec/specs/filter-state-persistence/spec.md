# Spec: filter-state-persistence

## Purpose

Preserve applied dataset-filter state in the conversation message history so it can be loaded again with the conversation.

## Requirements

### Requirement: Applied dataset state is serialized into a system message

When filter state is persisted, the frontend SHALL build a `Role.System` message with empty text content and one JSON attachment for each `DataQuery`. Each attachment's `data` SHALL be a JSON string containing the dataset URN, metadata, a `filters` array, and an explicit boolean `disabled` value. When a dataset title is present, the attachment title SHALL match it.

#### Scenario: Persist filters for each dataset

- **WHEN** applied filter state is persisted for one or more datasets
- **THEN** the resulting system message contains one JSON attachment per `DataQuery`, and parsing each attachment's `data` yields that dataset's URN, metadata, and filter array

### Requirement: Per-dataset filter serialization has a stable fallback

When a per-dataset filter map is supplied, the frontend SHALL use the mapped filters for that dataset. If the map has no entry, it SHALL preserve the `DataQuery`'s existing filters, or serialize an empty array when none exist. The `filters` property SHALL not be omitted.

#### Scenario: Dataset is absent from the per-dataset filter map

- **WHEN** the per-dataset filter map has no entry for a `DataQuery`
- **THEN** its existing filters are serialized, or `filters: []` is serialized when it has no saved filters

#### Scenario: Disabled state is absent from the source query

- **WHEN** a `DataQuery` has no `disabled` value
- **THEN** the serialized attachment contains `disabled: false`

### Requirement: Updating filter state replaces only a trailing system message

When the last conversation message is a system message, updating filter state SHALL replace that trailing message. When the last message is not a system message, the frontend SHALL append a new system message and SHALL leave any earlier system messages in place. Updating the message list SHALL NOT mutate the input array.

#### Scenario: The conversation ends with a system message

- **WHEN** filter state is persisted and the final message is a system message
- **THEN** that final system message is replaced and the message count does not increase

#### Scenario: The conversation ends with a non-system message

- **WHEN** filter state is persisted and the final message is not a system message
- **THEN** a new system message is appended after it

#### Scenario: Updating the message list

- **WHEN** a new filter system message is built
- **THEN** the original messages array remains unchanged

### Requirement: Python code attachments survive a filter-state rewrite

When rebuilding a system message, the frontend SHALL carry forward Python code attachments from the latest assistant message and the trailing system message being replaced. Attachments with the same title SHALL use the version from the system message being replaced.

#### Scenario: Preserve Python attachments from the assistant response

- **WHEN** a filter system message is created and the latest assistant message contains Python code attachments
- **THEN** those attachments are present in the rebuilt system message

#### Scenario: Prefer an updated Python attachment

- **WHEN** the assistant message and the trailing system message contain Python attachments with the same title but different content
- **THEN** the rebuilt system message contains the content from the trailing system message
