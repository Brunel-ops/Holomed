# ADR-007 - Scientific Collection and Deduplication Strategy

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED is designed to collect scientific publications from multiple sources.

A single publication may appear in several repositories and platforms simultaneously.

Examples:

- PubMed
- IEEE Xplore
- Nature
- Springer
- ScienceDirect
- arXiv
- Microsoft Research
- NVIDIA Research

Without a deduplication strategy, the platform would:

- Store duplicate records.
- Distort analytics.
- Produce inaccurate statistics.
- Generate redundant recommendations.
- Increase storage requirements.

A collection and deduplication strategy is required to ensure data consistency and traceability.

---

## Problem Statement

The same scientific publication may:

- Be indexed by multiple sources.
- Contain different metadata depending on the source.
- Provide richer information in one repository than another.
- Have different URLs while referring to the same publication.

The platform must identify those records and consolidate them without losing valuable information.

---

## Decision

HOLOMED adopts a centralized publication-first collection strategy.

Each publication is considered a unique scientific entity regardless of the number of sources through which it is discovered.

Deduplication relies on trusted scientific identifiers and metadata analysis.

The platform preserves all source references while maintaining a single master publication record.

---

## Scientific Collection Workflow

```text
Source Discovery
        ↓
Metadata Collection
        ↓
Validation
        ↓
Duplicate Detection
        ↓
Completeness Evaluation
        ↓
Metadata Consolidation
        ↓
Storage
        ↓
Analysis & Visualization
```

---

## Approved Collection Sources

### Scientific Repositories

- PubMed
- IEEE Xplore
- Nature
- Springer
- ScienceDirect
- arXiv

### Research Organizations

- Microsoft Research
- NVIDIA Research
- INSERM
- CNRS
- NIH

Additional sources may be added following the source governance process defined in the Data Collection Policy.

---

## Duplicate Detection Strategy

### Primary Identifiers

The following identifiers are considered authoritative:

#### DOI

```text
Digital Object Identifier
```

Examples:

```text
10.1038/s41746-024-01073-0
```

#### PMID

```text
PubMed Identifier
```

#### arXiv Identifier

```text
arXiv:2401.12345
```

These identifiers provide the highest level of confidence.

---

## Duplicate Detection Levels

### Level 1 - Exact Scientific Match

A duplicate is immediately detected when:

```text
DOI matches
OR
PMID matches
OR
arXiv ID matches
```

Confidence:

```text
100%
```

---

### Level 2 - Metadata Match

A duplicate candidate is detected when:

- Titles are identical.
- Authors are identical.
- Publication date is identical.

Confidence:

```text
High
```

---

### Level 3 - Similarity Match

A duplicate candidate is detected when:

- Title similarity ≥ 95%.
- Similar author list.
- Similar publication date.

Confidence:

```text
Medium
```

Manual validation rules may be applied in future versions.

---

## Completeness Evaluation

Duplicate records are compared before consolidation.

Each publication receives a completeness score.

### Scoring Model

| Metadata | Score |
|-----------|---------|
| DOI | 10 |
| PMID | 10 |
| Abstract | 20 |
| Authors | 20 |
| Organizations | 15 |
| Keywords | 15 |
| Technologies | 10 |

Maximum Score:

```text
100
```

---

## Master Record Strategy

When duplicates are identified:

### Step 1

Evaluate all candidate records.

### Step 2

Calculate completeness scores.

### Step 3

Select the richest publication record.

### Step 4

Preserve all source references.

### Step 5

Merge missing metadata whenever possible.

---

## Example

### Source A

```text
DOI
Title
Publication Date
```

Completeness Score:

```text
35
```

### Source B

```text
DOI
Title
Publication Date
Authors
Abstract
Organizations
```

Completeness Score:

```text
80
```

Result:

```text
Source B becomes the master record
```

while:

```text
Source A remains linked as a reference source
```

---

## Source Preservation

The system never discards source information.

All publication origins must remain traceable.

Model:

```text
Publication
        │
        ▼
PublicationSource
        ▲
        │
      Source
```

This ensures that:

- Collection history remains available.
- Auditability is preserved.
- Source reliability can be measured.

---

## Data Quality Rules

A publication may be rejected when:

- Essential metadata is missing.
- Source integrity cannot be verified.
- The publication falls outside HOLOMED monitoring scope.
- The record is corrupted or incomplete.

---

## Traceability Requirements

Each collected publication must retain:

```text
Source
Collection Date
Collection Timestamp
Deduplication Decision
Completeness Score
```

Traceability is mandatory.

---

## Duplicate Resolution Logging

Future implementations should maintain a dedicated log.

Example:

```text
DuplicateResolutionLog
(
 id,
 publication_id,
 duplicate_publication_id,
 match_type,
 source_priority,
 resolution_date
)
```

This log enables:

- Auditing.
- Quality reviews.
- Data lineage tracking.

---

## Governance Principles

The deduplication strategy follows:

### Reliability

Scientific identifiers take precedence.

### Transparency

Duplicate decisions must be explainable.

### Traceability

Source information is never lost.

### Data Preservation

Metadata should be consolidated whenever possible.

### Scalability

The strategy must support millions of records.

---

## Consequences

### Positive

- Reduced duplicate records.
- Improved recommendation quality.
- More accurate analytics.
- Better trend detection.
- Improved user experience.
- Strong scientific traceability.

### Negative

- More complex processing logic.
- Additional storage requirements.
- Increased computation during ingestion.

---

## Future Evolution

Future versions may introduce:

### Semantic Similarity Detection

Using:

- Embeddings
- Vector databases
- Large Language Models

to identify duplicates missed by metadata-based approaches.

---

### Citation-Based Matching

Duplicate detection using:

- Citation networks
- Reference graphs

---

### AI-Assisted Consolidation

Large Language Models may assist in:

- Metadata reconciliation.
- Similarity analysis.
- Duplicate confidence scoring.

---

## Related ADRs

```text
ADR-004 Data Governance

ADR-005 Database Domain Model

ADR-006 Recommendation and Personalization Engine
```

This decision establishes the reference strategy for collecting, validating, consolidating and preserving scientific information throughout the HOLOMED platform.