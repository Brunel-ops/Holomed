# ADR-005 - Database Domain Model

## Status

Accepted

## Date

2026-11-19

## Context

HOLOMED is a scientific intelligence platform focused on collecting, processing, analyzing and visualizing scientific publications related to emerging medical technologies.

The platform must support:

- Scientific publication aggregation.
- Duplicate detection and resolution.
- AI-powered summarization.
- Technology monitoring.
- Author and organization analysis.
- User personalization.
- Recommendation mechanisms.
- Knowledge management.
- Long-term traceability.

The database model must remain scalable and support future features such as recommendation engines, notifications, trend analysis and AI assistants.

---

## Decision

HOLOMED adopts a relational database model centered around the **Publication** entity.

The publication represents the primary business object of the platform and serves as the central point connecting all scientific, technological and user-related information.

PostgreSQL has been selected as the database engine.

---

## Conceptual Data Model (MCD)

```mermaid
erDiagram

    PUBLICATION {
        int id
        string doi
        string pmid
        string arxiv_id
        string title
        date publication_date
        string publication_url
        text original_text
        date collection_date
        int completeness_score
    }

    SOURCE {
        int id
        string name
        int reliability_score
        string src_type
    }

    AUTHOR {
        int id
        string name
        string speciality
    }

    TECHNOLOGY {
        int id
        string name
    }

    SUMMARY {
        int id
        text original_summary
        text ai_summary
    }

    ORGANIZATION {
        int id
        string name
        string country
        string type
    }

    CATEGORY {
        int id
        string name
        string description
    }

    USER {
        int id
        string username
        string email
        string password_hash
        string display_name
        datetime created_at
        string role
    }

    PUBLICATION ||--o{ PUBLICATION_SOURCE : uses
    SOURCE ||--o{ PUBLICATION_SOURCE : provides

    PUBLICATION ||--o{ PUBLICATION_AUTHOR : written_by
    AUTHOR ||--o{ PUBLICATION_AUTHOR : contributes

    PUBLICATION ||--o{ PUBLICATION_TECHNOLOGY : references
    TECHNOLOGY ||--o{ PUBLICATION_TECHNOLOGY : appears_in

    PUBLICATION ||--o{ PUBLICATION_ORGANIZATION : linked_to
    ORGANIZATION ||--o{ PUBLICATION_ORGANIZATION : produces

    TECHNOLOGY ||--o{ TECHNOLOGY_CATEGORY : classified_as
    CATEGORY ||--o{ TECHNOLOGY_CATEGORY : contains

    PUBLICATION ||--|| SUMMARY : summarized_by

    USER ||--o{ USER_AUTHOR_LIKE : likes
    AUTHOR ||--o{ USER_AUTHOR_LIKE : liked

    USER ||--o{ USER_TECHNOLOGY_LIKE : likes
    TECHNOLOGY ||--o{ USER_TECHNOLOGY_LIKE : liked

    USER ||--o{ USER_ORGANIZATION_LIKE : likes
    ORGANIZATION ||--o{ USER_ORGANIZATION_LIKE : liked

    USER ||--o{ PUBLICATION_BOOKMARK : bookmarks
    PUBLICATION ||--o{ PUBLICATION_BOOKMARK : saved
```

---

## Logical Data Model (MLD)

```text
Publication
------------
PK id
doi
pmid
arxiv_id
title
publication_date
publication_url
original_text
collection_date
completeness_score

Source
------------
PK id
name
reliability_score
src_type

PublicationSource
------------
PK publication_id
PK source_id

FK publication_id → Publication.id
FK source_id → Source.id

source_url
collected_at

Author
------------
PK id
name
speciality

PublicationAuthor
------------
PK publication_id
PK author_id

FK publication_id → Publication.id
FK author_id → Author.id

Technology
------------
PK id
name

PublicationTechnology
------------
PK publication_id
PK technology_id

FK publication_id → Publication.id
FK technology_id → Technology.id

Summary
------------
PK id
FK publication_id

original_summary
ai_summary

Organization
------------
PK id
name
country
type

PublicationOrganization
------------
PK publication_id
PK organization_id

FK publication_id → Publication.id
FK organization_id → Organization.id

Category
------------
PK id
name
description

TechnologyCategory
------------
PK technology_id
PK category_id

FK technology_id → Technology.id
FK category_id → Category.id

User
------------
PK id
username
email
password_hash
display_name
created_at
role

UserAuthorLike
------------
PK user_id
PK author_id

FK user_id → User.id
FK author_id → Author.id

liked_at

UserTechnologyLike
------------
PK user_id
PK technology_id

FK user_id → User.id
FK technology_id → Technology.id

liked_at

UserOrganizationLike
------------
PK user_id
PK organization_id

FK user_id → User.id
FK organization_id → Organization.id

liked_at

PublicationBookmark
------------
PK user_id
PK publication_id

FK user_id → User.id
FK publication_id → Publication.id

bookmarked_at
```

---

## Physical Data Model (MPD)

### Database Engine

```text
PostgreSQL
```

### Primary Constraints

```text
Publication
-----------
PRIMARY KEY (id)

UNIQUE (doi)
UNIQUE (pmid)
UNIQUE (arxiv_id)

User
-----------
PRIMARY KEY (id)

UNIQUE (username)
UNIQUE (email)

Source
-----------
PRIMARY KEY (id)

Technology
-----------
PRIMARY KEY (id)

Organization
-----------
PRIMARY KEY (id)
```

### Recommended Indexes

```text
idx_publication_doi
idx_publication_pmid
idx_publication_arxiv

idx_publication_date

idx_author_name

idx_source_name

idx_technology_name

idx_organization_name

idx_user_email
```

---

## Duplicate Detection Strategy

Duplicate publications are identified using:

### Primary Identifiers

- DOI
- PMID
- arXiv Identifier

### Secondary Validation

- Exact title match
- Publication date
- Author consistency
- Similarity score

---

## Duplicate Resolution Strategy

When duplicates are detected:

1. Metadata completeness is evaluated.
2. The completeness score is calculated.
3. Records are compared.
4. The richest version becomes the master record.
5. Missing metadata may be merged.
6. Source traceability is preserved.

### Completeness Score

```text
DOI                    10
PMID                   10
Summary                20
Authors                20
Organizations          15
Keywords               15
Technologies           10

Maximum Score         100
```

The publication with the highest score becomes the reference record.

---

## Personalization Strategy

Users can express preferences through:

### Author Likes

```text
UserAuthorLike
```

### Technology Likes

```text
UserTechnologyLike
```

### Organization Likes

```text
UserOrganizationLike
```

### Saved Publications

```text
PublicationBookmark
```

These mechanisms will support future recommendation capabilities.

---

## Design Principles

### Traceability

Every publication remains linked to its original source(s).

### Normalization

Relationships are managed through associative entities to avoid redundancy.

### Scalability

The model supports future growth and additional entities.

### Data Quality

Duplicate detection and scoring improve consistency.

### User-Centric Personalization

Users can tailor their scientific watch experience.

### Auditability

Data origin and transformations remain verifiable.

---

## Consequences

### Positive

- Strong duplicate management.
- Rich metadata preservation.
- Flexible recommendation capabilities.
- Support for advanced analytics.
- Excellent extensibility.
- Clear separation of responsibilities.

### Negative

- Higher number of relational tables.
- More complex SQL joins.
- Increased implementation effort.

---

## Future Evolution

Future database versions may introduce:

- Citation tracking.
- Research topics.
- Trend scoring.
- Personalized notifications.
- AI conversation memory.
- Knowledge graph integration.
- User recommendation engine.

Any significant modification of this data model must be documented through a new Architecture Decision Record.