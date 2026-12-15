# ADR 001: Use AWS Lambda as the default compute

- Status: Accepted
- Date: 2026-12-15

## Context

Workloads in this architecture are request driven or event driven, with uneven traffic and long idle periods. A small team should not carry the work of patching servers, sizing clusters, or tuning autoscaling. Cost should follow usage.

## Decision

Use AWS Lambda as the default compute for application logic. Keep functions small and single purpose. Reach for containers on Fargate only when a workload needs runs longer than the Lambda limit, a custom runtime footprint, or sustained high throughput where per-request pricing loses.

## Consequences

- Positive: no servers to manage, scaling from zero, pay per invocation, and a short path from code to production.
- Positive: each function has a narrow IAM role, which limits the blast radius.
- Negative: cold starts affect latency on infrequent paths. Mitigate with small bundles, and provisioned concurrency where it is justified.
- Negative: the 15 minute execution limit and the package size limits shape the design. Long jobs need to be split or moved to another service.
- Negative: local testing differs from the cloud. Integration tests must run against deployed stacks.
