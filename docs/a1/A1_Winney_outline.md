# Assessment 1 – System Design Proposal

**Project:** MetroCare Information Asset Register and Governance Database

**Unit:** ITSU3009 – Project 2

**Individual responsibility:** Database Design, Dataset, Asset Register, Classification and Search

## 1. Database Design Overview

- Purpose of the MetroCare database.
- Continuation of the Project 1 database design.
- Relationship between database design and functional requirements.
- PostgreSQL relational database architecture.

## 2. Detailed Entity Relationship Diagram

The ER diagram will include the following 12 entities:

1. User
2. UserProfile
3. Department
4. AssetType
5. Classification
6. RetentionRule
7. Asset
8. AssetReview
9. ReclassificationRequest
10. LifecycleRequest
11. AuditLog
12. Notification

The diagram will include attributes, primary keys, foreign keys, cardinalities and optional relationships using crow's foot notation.

## 3. Entity Relationships and Cardinalities

- User and UserProfile relationships.
- Asset and reference table relationships.
- Asset ownership and data stewardship.
- Asset reviews and classification requests.
- Lifecycle requests.
- Audit records and notifications.

## 4. Database Constraints and Data Integrity

- Primary key constraints.
- Foreign key constraints.
- Unique asset codes.
- Prevention of duplicate asset names within a department.
- Mandatory and optional fields.
- Classification and retention rules.
- Referential integrity.
- Database indexing and performance.

## 5. Technologies and Justification

A technology table organised by architectural layer, covering:

- Presentation layer.
- Application layer.
- Database layer.
- Security and communication layer.
- Deployment layer.
- Development and testing tools.

Each technology will include its version, purpose and reason for selection.

## 6. References

Verified technical documentation and academic sources using IEEE referencing.

## Planned Deliverables

- Detailed ER diagram in draw.io format.
- ER diagram exported as PNG.
- Written explanation of entities and relationships.
- Database constraints and validation rules.
- Technology selection and justification table.
- Approximately six pages of report content.