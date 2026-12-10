# ADR-010 - Scientific Knowledge Graph Architecture

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED collects and structures scientific information from multiple sources.

The platform stores:

- Publications
- Authors
- Technologies
- Organizations
- Categories
- Sources
- User Interests

As the platform grows, relationships between entities become increasingly important.

Traditional relational queries remain effective for transactional operations but become more complex for advanced exploration and discovery.

A graph-oriented representation is required to facilitate knowledge discovery and scientific intelligence.

---

## Problem Statement

Scientific ecosystems are highly interconnected.

Examples:

- An author may contribute to multiple technologies.
- A publication may belong to several categories.
- Organizations may collaborate on the same topics.
- Users may follow technologies connected to emerging trends.

These relationships form a network rather than a hierarchy.

The platform requires a structure capable of representing those connections efficiently.

---

## Decision

HOLOMED adopts a Knowledge Graph strategy as a complementary layer to the relational PostgreSQL database.

PostgreSQL remains the source of truth.

The knowledge graph is generated from validated relational data.

---

## Objectives

The knowledge graph aims to:

- Visualize scientific ecosystems.
- Discover hidden relationships.
- Support recommendation systems.
- Enable trend detection.
- Facilitate exploratory analysis.
- Support future AI-powered reasoning.

---

## Graph Architecture

```mermaid
flowchart LR

    Publication --> Author
    Publication --> Technology
    Publication --> Organization
    Publication --> Source

    Technology --> Category

    User --> Technology
    User --> Author
    User --> Organization

    Publication --> Summary

    Author --> Organization

    Technology --> Technology
```

---

## Graph Entities

### Publication

Represents a scientific publication.

Examples:

```text
Digital Twins in Healthcare
AI-Assisted Medical Imaging
```

---

### Author

Represents a researcher or contributor.

Examples:

```text
Researcher A
Researcher B
```

---

### Technology

Represents an emerging technology.

Examples:

```text
Digital Twin

Medical Holography

Artificial Intelligence

Mixed Reality
```

---

### Organization

Represents:

- Universities
- Research centers
- Companies
- Laboratories

Examples:

```text
MIT

Harvard

INSERM

Microsoft Research
```

---

### Category

Represents thematic groupings.

Examples:

```text
Healthcare

AI

Medical Imaging
```

---

### Source

Represents publication origins.

Examples:

```text
PubMed

IEEE

Nature
```

---

### User

Represents platform users and scientific interests.

---

## Graph Relationships

### Publication → Author

```text
WRITTEN_BY
```

---

### Publication → Technology

```text
USES
```

---

### Publication → Organization

```text
PUBLISHED_BY
```

---

### Publication → Source

```text
DISCOVERED_FROM
```

---

### Technology → Category

```text
BELONGS_TO
```

---

### User → Technology

```text
INTERESTED_IN
```

---

### User → Author

```text
FOLLOWS
```

---

### User → Organization

```text
TRACKS
```

---

### Technology → Technology

```text
RELATED_TO
```

Example:

```text
Digital Twin
↔
Medical Simulation
```

---

## Graph Generation Workflow

```mermaid
flowchart TD

    A[Scientific Sources]
    B[n8n Collection]
    C[PostgreSQL]
    D[Knowledge Graph Builder]
    E[Graph Visualization]
    F[Recommendation Engine]
    G[AI Assistant]

    A --> B
    B --> C

    C --> D

    D --> E
    D --> F
    D --> G
```

---

## Visualization Strategy

Future visualizations may include:

### Technology Network

```text
Technology ↔ Technology
```

Shows technological convergence.

---

### Research Ecosystem

```text
Organization ↔ Author ↔ Publication
```

Shows research communities.

---

### Scientific Influence Network

```text
Technology
    ↓
Publication
    ↓
Organization
```

Highlights influential actors.

---

### User Interest Network

```text
User
    ↓
Interests
    ↓
Publications
```

Supports personalization.

---

## Recommendation Integration

The graph will support:

### Technology Recommendations

```text
Users interested in:
Digital Twin

May also be interested in:
Medical Simulation
AI Healthcare
```

---

### Author Recommendations

```text
Based on publication proximity
```

---

### Organization Recommendations

```text
Based on research similarity
```

---

## AI Integration

Future AI agents may leverage the graph to:

- Explain relationships.
- Discover emerging trends.
- Identify influential organizations.
- Support scientific exploration.

Example:

```text
Which organizations are leading research
in holographic medicine?
```

The graph supports contextual responses.

---

## Storage Strategy

Phase 1:

```text
Graph generated dynamically from PostgreSQL
```

Phase 2:

Potential adoption of:

```text
Neo4j

Memgraph

Apache AGE
```

if graph complexity increases.

PostgreSQL remains the authoritative source.

---

## Design Principles

### Traceability

All graph nodes must originate from validated relational data.

### Explainability

Relationships must remain understandable.

### Scalability

The graph must support large scientific ecosystems.

### Modularity

Graph services remain independent from the database.

### Data Preservation

No graph relationship exists without source evidence.

---

## Consequences

### Positive

- Better scientific exploration.
- Improved recommendation quality.
- Advanced trend discovery.
- Future AI reasoning support.
- High visualization potential.

### Negative

- Additional processing complexity.
- Additional infrastructure requirements.
- Relationship maintenance overhead.

---

## Future Evolution

Future versions may support:

- Citation networks.
- Research collaboration networks.
- Semantic similarity graphs.
- AI-generated relationship hypotheses.
- Real-time scientific ecosystem maps.

---

## Related ADRs

```text
ADR-005 Database Domain Model

ADR-006 Recommendation and Personalization Engine

ADR-007 Scientific Collection and Deduplication Strategy

ADR-008 Data Collection Orchestration and Workflow Architecture

ADR-009 Artificial Intelligence and Summarization Architecture
```

This decision establishes the scientific knowledge graph as the primary relationship exploration layer of the HOLOMED platform.