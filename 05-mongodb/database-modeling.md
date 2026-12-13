
# MongoDB Database Modeling

## Overview

MongoDB is a document-oriented database that
stores data in BSON documents.

Schema design should reflect application access
patterns and consistency requirements.

## Embedding

Related information is stored within one document.

Advantages:
- Efficient related data retrieval
- Single-document atomic updates
- Reduced cross-collection queries

Limitations:
- Document growth
- Data duplication
- Large or unbounded arrays

## Referencing

Related documents are stored separately and
associated through identifiers.

Advantages:
- Independent entity lifecycles
- Reduced duplication
- Suitable for large relationships

Limitations:
- Additional queries or aggregation
- More complex consistency management

## Relationship Types

### One-to-One

Embed when the data shares a lifecycle and
is frequently accessed together.

### One-to-Many

Embed bounded collections where appropriate.

Reference large or independently growing collections.

### Many-to-Many

Use references or association collections according
to query patterns.

## Mongoose

Mongoose provides object data modeling for MongoDB.

Capabilities:
- Schemas
- Models
- Validation
- Middleware
- Population
- Query construction

Mongoose validation does not replace database-level
constraints where those constraints are required.

## Schema Design Process

1. Identify business entities.
2. Define access patterns.
3. Identify relationships.
4. Determine atomic update requirements.
5. Choose embedding or referencing.
6. Design indexes.
7. Evaluate document growth.

## Best Practices

- Design around actual query patterns.
- Avoid unbounded document growth.
- Enforce uniqueness with database indexes.
- Avoid unnecessary duplication.
- Plan schema evolution.

## References

- https://www.mongodb.com/docs/manual/data-modeling/
- https://mongoosejs.com/docs/

[Back to Handbook](../README.md)
