# Knowledge Navigation Example

This flat example uses its startup entry as the index. Applied projects use
their own approved knowledge configuration.

## Navigation Hints

No navigation hints yet.

## Reference material

- [Templates](_template/index.md) — field shapes and ADR structure.
- [Illustrations](_example/index.md) — non-authoritative worked examples.
- [Action log](log.md) — only for historical, audit, contradiction, or lint needs.
- [Validation layout](validation-layout.yaml) — explicit example classifications.

## Retrieval rule

Read the configured startup entry and use its `## Navigation Hints` if it
serves as the matching index. Otherwise, follow the configured route to the
matching index and use its hints. Continue to the relevant topic and focused
`source_refs` before broader searches. If navigation is absent, stale,
contradictory, or insufficient, record the reason and evidence for a narrow
expansion.

## Retention rule

Read existing knowledge first; update or merge before creating pages. Maintain
metadata, descriptions, references, affected navigation, and actual action log
entries. Run applicable checks after the final write, including the log. Required
failed or unavailable checks block an `updated` Knowledge Outcome.
