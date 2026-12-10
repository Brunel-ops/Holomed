# ADR-008 - Data Collection Orchestration and Workflow Architecture

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED relies on the continuous collection of scientific publications originating from multiple sources.

The platform must:

- Collect publications from heterogeneous sources.
- Normalize metadata.
- Detect duplicates.
- Generate AI-powered summaries.
- Store validated records.
- Maintain traceability.
- Produce analytical and recommendation-ready datasets.

A workflow orchestration strategy is required to automate the collection pipeline while maintaining reliability, observability and governance.

---

## Problem Statement

Scientific data originates from multiple providers with different:

- APIs
- Metadata formats
- Publication structures
- Update frequencies
- Quality levels

Without orchestration:

- Data collection becomes difficult to maintain.
- Manual intervention increases.
- Error handling becomes inconsistent.
- Traceability becomes difficult.

HOLOMED requires a centralized orchestration layer.

---

## Decision

HOLOMED adopts an orchestration-first architecture using:

```text
n8n
```

as the primary workflow engine.

n8n becomes responsible for:

- Data collection.
- Data validation.
- Deduplication orchestration.
- AI enrichment orchestration.
- Persistence operations.
- Notification workflows.
- Monitoring and reporting.

The database layer remains independent from workflow execution.

---

## Architecture Overview

```mermaid
flowchart TD

    A[Scientific Sources]
    B[Collection Workflows]
    C[Validation Layer]
    D[Deduplication Service]
    E[AI Enrichment Service]
    F[PostgreSQL]
    G[Dashboard]
    H[Recommendation Engine]
    I[Notifications]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    F --> G
    F --> H
    F --> I
```

---

## Workflow Categories

### Collection Workflows

Responsible for retrieving:

- Publications
- Metadata
- Source information

Examples:

```text
PubMed Workflow
IEEE Workflow
Nature Workflow
arXiv Workflow
```

---

### Processing Workflows

Responsible for:

- Validation
- Metadata enrichment
- Classification
- Deduplication

---

### AI Workflows

Responsible for:

- Summary generation
- Keyword extraction
- Topic classification
- Trend identification

---

### Distribution Workflows

Responsible for:

- Dashboard refresh
- Notifications
- Future newsletter generation
- Future recommendation updates

---

## Workflow Lifecycle

Each workflow follows the lifecycle below.

```text
Created
    ↓
Validated
    ↓
Tested
    ↓
Published
    ↓
Monitored
    ↓
Updated
```

---

## Data Collection Frequency

Initial frequency:

```text
Weekly
```

Future frequencies:

```text
Daily
Hourly
Real-time
```

depending on source capabilities and project requirements.

---

## Error Handling Strategy

Every workflow must include:

### Validation Checks

Verify:

- Required metadata.
- Source availability.
- Identifier integrity.

---

### Retry Logic

Temporary failures may trigger:

```text
Retry 1
Retry 2
Retry 3
```

before escalation.

---

### Logging

Failures must be logged.

Examples:

```text
API unavailable
Timeout
Invalid response
Duplicate resolution failure
```

---

## Traceability Requirements

Every collection job must record:

```text
Source Name
Workflow Name
Execution Date
Execution Time
Collected Record Count
Status
```

Traceability is mandatory.

---

## Workflow Versioning

Workflow changes must be versioned through Git.

Directory structure:

```text
automation/
└── workflows/
```

Recommended naming:

```text
WF-001-pubmed-collection.json

WF-002-ieee-collection.json

WF-003-deduplication.json

WF-004-summary-generation.json
```

---

## Separation of Responsibilities

### n8n

Responsible for:

- Orchestration
- Scheduling
- Integration
- Workflow execution

---

### PostgreSQL

Responsible for:

- Persistence
- Querying
- Relationships
- Historical storage

---

### AI Layer

Responsible for:

- Summaries
- Classification
- Semantic processing

---

### Frontend

Responsible for:

- Visualization
- User interaction
- Personalization

---

## Monitoring Strategy

Future monitoring should include:

### Workflow Metrics

- Success rate
- Failure rate
- Execution duration
- Volume collected

---

### Data Quality Metrics

- Duplicate rate
- Metadata completeness
- Source reliability

---

### System Metrics

- Database health
- Workflow latency
- API availability

---

## Security Principles

Workflows must:

- Use environment variables.
- Never expose API keys.
- Use encrypted secrets when available.

Credentials must never be stored inside:

```text
README
Documentation
Source Code
Git Repository
```

---

## Future Evolution

Future versions may introduce:

### Event-Driven Architecture

```text
Source Change
        ↓
Event
        ↓
Processing
```

---

### AI-Based Collection Prioritization

Identify high-value publications before processing.

---

### Multi-Agent Processing

Specialized AI agents:

```text
Collector Agent

Classification Agent

Summarization Agent

Recommendation Agent
```

---

### Knowledge Graph Ingestion

Future workflows may automatically build:

```text
Publication Graphs

Technology Graphs

Research Organization Graphs
```

---

## Design Principles

The orchestration layer follows:

### Reliability

Collection must remain predictable.

### Observability

Workflow execution must be measurable.

### Scalability

New sources can be added easily.

### Maintainability

Workflow logic must remain modular.

### Traceability

Every processing action must be auditable.

---

## Consequences

### Positive

- Centralized workflow management.
- Reduced manual workload.
- Easier maintenance.
- Improved traceability.
- Faster integration of new sources.

### Negative

- Additional infrastructure dependency.
- Workflow maintenance overhead.
- Learning curve for complex workflows.

---

## Related ADRs

```text
ADR-004 Data Governance

ADR-005 Database Domain Model

ADR-006 Recommendation and Personalization Engine

ADR-007 Scientific Collection and Deduplication Strategy
```

This decision establishes the reference architecture for all collection, processing, enrichment and orchestration mechanisms within the HOLOMED platform.