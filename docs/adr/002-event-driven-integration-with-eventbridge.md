# ADR 002: Integrate services through events on EventBridge

- Status: Accepted
- Date: 2026-12-15

## Context

Components need to react to changes made by other components, such as an order being created. Direct synchronous calls couple services in time and in schema, and a slow consumer slows the producer. New consumers should not require changes to the producer.

## Decision

Publish domain events to Amazon EventBridge and let consumers subscribe through rules. Events carry a versioned schema and a small, stable payload. Consumers that need buffering or retry control receive events through an SQS queue with a dead-letter queue. Synchronous calls remain for queries that need an immediate answer.

## Consequences

- Positive: producers and consumers evolve independently, and adding a consumer needs no producer change.
- Positive: rules filter by event content, and archive and replay support recovery and debugging.
- Negative: delivery is at least once, so consumers must be idempotent.
- Negative: the flow of a business process is harder to follow. Correlation IDs and tracing are required.
- Negative: event schemas become a public contract and need versioning discipline.
