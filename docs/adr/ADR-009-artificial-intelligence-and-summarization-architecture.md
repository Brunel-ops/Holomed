# ADR-009 - Artificial Intelligence and Summarization Architecture

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED relies on artificial intelligence to assist users in navigating scientific literature and identifying emerging medical technologies.

The platform requires capabilities such as:

- Scientific publication summarization.
- Technology classification.
- Keyword extraction.
- Topic identification.
- Trend analysis assistance.
- Future conversational interactions.

The selected AI architecture must remain aligned with the project's principles:

- Open source orientation.
- Data governance.
- Traceability.
- Scalability.
- Cost control.
- Scientific transparency.

---

## Problem Statement

Scientific publications often contain:

- Complex terminology.
- Long research papers.
- Technical language.
- Large volumes of information.

Users require concise and understandable summaries while preserving scientific accuracy.

The AI solution must support this process without compromising data privacy or project sustainability.

---

## Decision

HOLOMED adopts:

```text
Ollama
```

as the primary AI inference platform.

OpenAI and external providers may be supported in the future but are not considered the reference architecture.

The project will prioritize locally hosted Large Language Models.

---

## AI Architecture Overview

```mermaid
flowchart TD

    A[Scientific Publication]
    B[Preprocessing]
    C[Ollama]
    D[Summary Generation]
    E[Classification]
    F[Keyword Extraction]
    G[Database]
    H[User Interface]

    A --> B
    B --> C

    C --> D
    C --> E
    C --> F

    D --> G
    E --> G
    F --> G

    G --> H
```

---

## Objectives

The AI layer aims to:

- Improve scientific accessibility.
- Reduce reading time.
- Identify relevant technologies.
- Support scientific monitoring.
- Enable future recommendation capabilities.

---

## AI Responsibilities

### Summarization

Generate concise summaries of publications.

Inputs:

```text
Title
Abstract
Publication Metadata
```

Output:

```text
AI Summary
```

The original publication text remains preserved.

---

### Classification

Automatically identify:

- Technologies
- Domains
- Research areas

Examples:

```text
Digital Twin

Medical Imaging

Artificial Intelligence

Mixed Reality

Holography
```

---

### Keyword Extraction

Generate keywords that:

- Improve search.
- Support recommendation.
- Improve categorization.

---

### Trend Support

Future versions may assist in:

- Trend detection.
- Topic clustering.
- Innovation monitoring.

AI remains an assistant and does not replace analytical validation.

---

## Model Selection Strategy

Supported model families may include:

### Mistral

Recommended usage:

```text
Scientific Summarization
```

---

### Llama

Recommended usage:

```text
General Analysis
```

---

### Qwen

Recommended usage:

```text
Classification
```

---

### DeepSeek

Recommended usage:

```text
Advanced Research Analysis
```

---

### Gemma

Recommended usage:

```text
Lightweight Inference
```

---

## Data Privacy Principles

HOLOMED prioritizes local processing.

Benefits:

- No external API dependency.
- Reduced data exposure.
- Better governance.
- Better reproducibility.

Publication content remains under project control.

---

## Prompt Engineering Principles

Prompts must:

- Remain deterministic.
- Minimize hallucinations.
- Preserve scientific meaning.
- Avoid unsupported statements.

---

### Example Instructions

The model should:

```text
Summarize the publication.

Preserve factual information.

Do not invent findings.

Do not interpret results beyond the original text.
```

---

## Hallucination Prevention Strategy

AI-generated content must:

- Remain linked to the source publication.
- Preserve traceability.
- Clearly indicate AI generation.

The system must not:

- Fabricate references.
- Create scientific claims.
- Invent experimental results.

---

## Storage Strategy

Both versions must be stored:

### Original Summary

```text
summary.original_summary
```

### AI Summary

```text
summary.ai_summary
```

This enables verification and auditing.

---

## Transparency Principle

Users must be able to distinguish:

```text
Original Publication Content
```

from

```text
AI Generated Content
```

All generated summaries should include visual identification.

Example:

```text
Generated AI Summary
```

---

## Future Evolution

Future versions may introduce:

### Conversational Assistant

Users may ask:

```text
What are the latest advances in holography?

Which organizations are working on medical digital twins?

What are the current trends in AI-assisted healthcare?
```

---

### Retrieval-Augmented Generation (RAG)

The platform may combine:

```text
Scientific Database
+
Vector Search
+
Ollama
```

to provide grounded answers.

---

### Multi-Agent AI

Potential future agents:

```text
Summarization Agent

Classification Agent

Recommendation Agent

Trend Analysis Agent
```

---

## Design Principles

The AI layer follows:

### Transparency

Generated content must remain identifiable.

### Traceability

Outputs must remain linked to source publications.

### Privacy

Scientific content should remain under project control.

### Reproducibility

Outputs should be explainable and consistent.

### Modularity

Models can be replaced without redesigning the platform.

---

## Consequences

### Positive

- Reduced operating costs.
- Better privacy.
- Open-source alignment.
- Greater model flexibility.
- Full infrastructure control.

### Negative

- Local hardware requirements.
- Model maintenance responsibilities.
- Potentially lower performance than some proprietary models.

---

## Related ADRs

```text
ADR-004 Data Governance

ADR-005 Database Domain Model

ADR-006 Recommendation and Personalization Engine

ADR-007 Scientific Collection and Deduplication Strategy

ADR-008 Data Collection Orchestration and Workflow Architecture
```

This decision establishes the reference architecture for all AI-powered capabilities within the HOLOMED platform.