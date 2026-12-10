# ADR-006 - Recommendation and Personalization Engine

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED aims to provide a personalized scientific monitoring experience.

Users of the platform may have different interests depending on:

- Technologies.
- Authors.
- Research organizations.
- Scientific domains.
- Emerging trends.

The platform must be capable of adapting the displayed content according to user preferences while maintaining transparency and traceability of recommendation mechanisms.

The recommendation system must initially remain simple and deterministic while supporting future AI-driven recommendation capabilities.

---

## Decision

HOLOMED adopts a preference-based recommendation model.

Recommendations are generated from explicit user interactions and stored preferences.

The first version of the recommendation engine relies on:

- User likes.
- Publication bookmarks.
- Technology associations.
- Author associations.
- Organization associations.

No black-box recommendation model will be used in the first version.

---

## Objectives

The recommendation engine aims to:

- Personalize the user experience.
- Reduce information overload.
- Highlight relevant publications.
- Improve technology monitoring efficiency.
- Increase user engagement.
- Support targeted scientific discovery.

---

## Personalization Model

User preferences are represented through dedicated relational entities.

### Technology Preferences

```text
UserTechnologyLike
(
 user_id,
 technology_id,
 liked_at
)
```

Examples:

- Digital Twin
- Holography
- Medical Imaging
- Artificial Intelligence

---

### Author Preferences

```text
UserAuthorLike
(
 user_id,
 author_id,
 liked_at
)
```

Examples:

- Researchers
- Scientists
- Medical experts

---

### Organization Preferences

```text
UserOrganizationLike
(
 user_id,
 organization_id,
 liked_at
)
```

Examples:

- MIT
- Harvard Medical School
- Microsoft Research
- INSERM

---

### Saved Publications

```text
PublicationBookmark
(
 user_id,
 publication_id,
 bookmarked_at
)
```

Bookmarks are considered strong indicators of user interest.

---

## Recommendation Strategy

### Level 1 - Explicit Preferences

Recommendations are generated from:

- Liked technologies.
- Followed authors.
- Followed organizations.
- Saved publications.

Priority is given to content directly matching user preferences.

---

### Level 2 - Related Content

The platform may recommend publications sharing:

- Technologies.
- Categories.
- Authors.
- Organizations.

Examples:

```text
User likes Digital Twin

→ Recommend publications tagged with:
   - Digital Twin
   - Personalized Medicine
   - Medical Simulation
```

---

### Level 3 - Trending Content

The platform may recommend:

- Highly discussed technologies.
- Fast-growing technologies.
- Frequently bookmarked publications.
- Emerging scientific topics.

Trending content remains clearly identified.

---

## Recommendation Scoring

The recommendation score may combine:

```text
Technology Match
+
Author Match
+
Organization Match
+
Bookmark Similarity
+
Trend Score
```

Higher scores indicate higher recommendation relevance.

---

## Transparency Principle

HOLOMED must remain transparent regarding recommendations.

Users should be able to understand why content is being recommended.

Examples:

```text
Recommended because:

- You follow Digital Twin
- You bookmarked similar publications
- The publication references Microsoft Research
```

---

## Privacy Principles

Personalization data belongs to the user.

The platform must:

- Store only necessary preference information.
- Allow users to modify preferences.
- Allow users to remove preferences.
- Respect applicable data protection regulations.

Passwords must never be stored in plain text.

Only password hashes are stored.

---

## Future Evolution

Future versions may introduce:

### Collaborative Filtering

Recommendations based on users with similar interests.

---

### Content-Based Recommendation

Recommendations based on semantic similarity between publications.

---

### AI-Assisted Recommendation

Integration with:

- OpenAI
- Ollama
- Local LLMs

for contextual recommendation generation.

---

### Knowledge Graph Recommendations

Use of relationships between:

- Publications
- Technologies
- Authors
- Organizations

to identify hidden connections and emerging trends.

---

## Design Principles

The recommendation engine follows:

### Transparency

Users must understand recommendations.

### Relevance

Recommendations must provide scientific value.

### Privacy

User preference data remains protected.

### Scalability

The model must support future recommendation algorithms.

### Traceability

Recommendation criteria must remain auditable.

---

## Consequences

### Positive

- Improved user experience.
- Better information discoverability.
- Personalized scientific monitoring.
- Future AI integration readiness.
- Support for trend detection.

### Negative

- Additional database relationships.
- Increased query complexity.
- Additional maintenance effort.

---

## Related ADRs

```text
ADR-004 Data Governance

ADR-005 Database Domain Model
```

This decision establishes the foundation for all future personalization and recommendation capabilities within HOLOMED.