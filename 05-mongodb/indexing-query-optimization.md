
# MongoDB Indexing and Query Optimization

## Overview

Indexes help MongoDB locate and sort documents
without scanning every document when an appropriate
index can support the query.

## Index Types

- Single-field indexes
- Compound indexes
- Multikey indexes
- Unique indexes
- TTL indexes
- Partial indexes
- Text indexes

## Compound Indexes

Compound indexes contain multiple fields.

Field order affects which filters and sorting
operations can efficiently use the index.

## ESR Guideline

Equality
Sort
Range

The ESR guideline helps design compound indexes
for common query patterns.

Highly selective range filters may justify a
different ordering depending on the workload.

## Unique Index

Enforces uniqueness for indexed values.

Mongoose's unique schema option is an index
declaration, not an ordinary validation rule.

## TTL Index

Automatically removes eligible expired documents
through background processing.

Deletion is not guaranteed at the exact expiration time.

## Explain Plans

Use explain with execution statistics to inspect
query behavior.

Important indicators:
- Winning query plan
- Documents examined
- Keys examined
- Documents returned
- Execution time

## COLLSCAN vs IXSCAN

COLLSCAN indicates collection scanning.

IXSCAN indicates index scanning.

An index scan is not automatically optimal.
Evaluate selectivity and total query cost.

## Mongoose Query Optimization

- Retrieve only required fields.
- Use lean for suitable read-only queries.
- Avoid unnecessary population.
- Apply pagination.
- Design appropriate indexes.

Lean results do not provide all Mongoose document
features.

## Index Trade-offs

Indexes consume storage and memory and add
maintenance cost to write operations.

Avoid creating indexes without workload evidence.

## References

- https://www.mongodb.com/docs/manual/indexes/
- https://www.mongodb.com/docs/manual/reference/explain-results/

[Back to Handbook](../README.md)
