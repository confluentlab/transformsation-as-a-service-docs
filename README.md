# Transformations-as-a-Service (TAAS)

**Configuration-first, stateless transformation for Kafka Connect pipelines.**

Transformations-as-a-Service (TAAS) is a private-code Java platform that brings reusable, configuration-driven transformation to Kafka Connect SMT workflows. It is designed for teams that want consistent record-level transformation behavior across many pipelines without creating and operating custom consumer code for every integration.

## Why this exists

As Kafka adoption grows, many teams end up building one-off transformation consumers and small pipeline-specific services.
That approach solves short-term delivery needs, but often creates long-term friction:

- duplicated logic across domains and teams
- slow delivery when each new pipeline needs custom code
- inconsistent output contracts and validation behavior
- extra operational overhead from maintaining many bespoke services

TAAS exists to replace that pattern for stateless transformation workloads with a shared platform layer inside Kafka Connect.

## What TAAS does

TAAS provides a configuration-first transformation layer on top of Kafka Connect SMT.
Instead of writing pipeline-specific transformation code, teams define reusable mappings and apply them across connectors and sink targets.

This enables:

- faster rollout of new integrations
- consistent transformation behavior across teams
- lower operational complexity for stateless, per-record processing

## Where TAAS fits

TAAS is best suited for organizations running Kafka or Confluent-based platforms that need to transform complex nested payloads before delivery to downstream systems.

Common fit profiles:

- data platform and platform engineering teams
- enterprise integration and interoperability teams
- regulated data domains with complex JSON contracts (for example finance and healthcare)

## Key capabilities

- configuration-driven transformation rules
- reusable mappings across multiple pipelines
- deep nested JSON extraction and shaping
- conditional logic, including case-style branching and coalesce patterns
- fallback field selection for sparse or variable payloads
- array filtering and item selection
- type coercion, formatting, and masking
- multi-sink output shaping for different destination contracts
- runtime-updatable mappings
- high-throughput execution model designed for Kafka Connect scale

## How this solves the custom-consumer-per-pipeline problem

Traditional approach:

- each new source-to-sink flow introduces new transformation code
- teams duplicate parsing and mapping logic in separate services
- operational ownership fragments across many custom components

TAAS approach:

- define transformation intent in configuration
- reuse mapping logic across similar pipelines
- execute stateless transformation directly in Kafka Connect runtime
- reduce bespoke consumer code footprint while improving consistency

## Example use cases

- normalize healthcare claims-style payloads into sink-ready records
- standardize nested event contracts across multiple consuming systems
- apply consistent formatting and masking policies before persistence
- publish different sink-specific shapes from the same source stream

## Sink and ecosystem compatibility

TAAS has been validated against common targets such as:

- relational databases (JDBC-style targets, including PostgreSQL)
- document databases (including MongoDB)
- object storage (including S3-compatible storage)
- analytics and warehouse systems (including Snowflake)

These references indicate benchmark and validation coverage, not product certifications.

## Benchmarks and validation

TAAS has been benchmarked under high-throughput workloads and validated with large nested payloads in representative claims-style scenarios.

Public benchmark highlights from current measured runs:

| Workload | Observed result |
|---|---|
| Sustained run (10 minutes), ~50k msg/s offered | ~49,979 msg/s transformed with closely matched sink throughput |
| Burst run (1 minute), ~100k msg/s offered | ~70,049 msg/s transformed in-window; backlog drained after burst |
| Burst run (1 minute), ~200k msg/s offered at 12 tasks | ~121,103 msg/s transformed in-window with strong parallel scaling |
| Sustained heavy run (5 minutes), ~200k msg/s offered at 12 tasks | ~80,041 msg/s transformed in-window; downstream path saturation observed |

Benchmark positioning notes:

- TAAS is designed for Kafka Connect scale.
- Performance claims are limited to measured runs.
- End-to-end ceilings can depend on sink behavior and downstream write capacity.

## What TAAS is NOT

- not a stateful stream processing engine
- not a replacement for Flink or Spark
- not intended for cross-record joins, windowed aggregations, or stateful processing patterns
- not a generic ETL replacement for every batch and orchestration workload

TAAS is intentionally focused on stateless, per-record transformation in Kafka Connect pipelines.

## Design principles

- configuration over bespoke pipeline code
- reuse over repeated implementation
- consistent semantics over team-by-team drift
- operational simplicity within existing Kafka Connect operations
- enterprise-safe evolution without exposing internal implementation details

## Public-Safe Architecture Overview

At a high level, TAAS separates transformation intent from runtime execution:

- Platform teams define reusable mapping policies once.
- Kafka Connect applies those policies in-flight to each record.
- Pipelines emit sink-ready output shapes while preserving stateless per-record behavior.

This repository focuses on public, outcome-oriented documentation and intentionally omits implementation-sensitive internals.

## Claims-like FHIR test payload

A sanitized claims-style FHIR payload used for nested transformation testing is included at:

- [claims-fhir-test-payload.json](./benchmarks/cross_tool/payloads/claims-fhir-test-payload.json)

## Who this is for

- Kafka and Confluent platform teams
- data platform engineers reducing custom pipeline code
- integration teams standardizing nested payload transformation
- organizations that need consistent, reusable stateless transformation patterns

## Status

Actively developed private-code platform with production-oriented goals, benchmark-backed validation, and ongoing hardening for enterprise workloads.

## Future direction

Near-term direction includes broader mapping reuse patterns, stronger governance and observability workflows, and continued throughput and operability improvements under complex nested payloads.
