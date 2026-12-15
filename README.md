# aws-serverless-reference-architecture

A reference architecture for event-driven AWS serverless systems, with CDK scaffolding, decision records, and diagrams.

<!-- CI badge: add after setting up GitHub Actions -->

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Architecture Decision Records](#architecture-decision-records)
- [Repository Layout](#repository-layout)
- [Getting Started](#getting-started)
- [License](#license)

## Overview

This repository captures how I design serverless systems on AWS. It favors managed services, small single-purpose Lambda functions, and events as the integration contract between components. The infrastructure is defined in AWS CDK with TypeScript.

The content grows in steps. For now it holds the architecture diagram and the first decisions. The CDK app under `infrastructure/` is scaffolding and will be filled in as the reference implementation takes shape.

## Architecture

The diagram source is in [diagrams/architecture.mmd](diagrams/architecture.mmd). It shows a request entering through API Gateway, a Lambda function that writes state to DynamoDB, and events flowing through EventBridge to asynchronous consumers.

## Architecture Decision Records

| ADR | Title | Status |
| --- | --- | --- |
| [001](docs/adr/001-serverless-compute-with-lambda.md) | Use AWS Lambda as the default compute | Accepted |
| [002](docs/adr/002-event-driven-integration-with-eventbridge.md) | Integrate services through events on EventBridge | Accepted |

## Repository Layout

```
.
├── diagrams/            Mermaid diagram sources
├── docs/adr/            Architecture decision records
└── infrastructure/
    ├── bin/             CDK app entry point (placeholder)
    └── lib/             CDK stacks and constructs (placeholder)
```

## Getting Started

Placeholder. Setup and deploy instructions will be added together with the first CDK stack.

## License

Released under the [MIT License](LICENSE).
