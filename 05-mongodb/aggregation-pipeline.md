
# MongoDB Aggregation Pipeline

## Overview

The aggregation pipeline processes documents through
a sequence of stages.

It supports filtering, transformation, grouping,
joining and analytical operations.

## Common Stages

### $match

Filters documents according to conditions.

### $project

Selects, excludes or computes output fields.

### $group

Groups documents and calculates aggregate values.

### $sort

Orders documents.

### $limit

Restricts the number of output documents.

### $skip

Skips a specified number of documents.

### $lookup

Performs a join-like operation with another collection.

### $unwind

Produces separate output documents from array elements.

### $facet

Runs multiple aggregation sub-pipelines over
the same input.

## Common Applications

- Sales summaries
- Operational dashboards
- Monthly reports
- Category-level statistics
- Resource utilization reports

## Optimization Strategies

- Apply selective filters early when appropriate.
- Use indexes for eligible initial stages.
- Avoid unnecessary document expansion.
- Limit expensive joins.
- Evaluate sorting and grouping memory usage.
- Inspect execution plans.

MongoDB can automatically reorder or optimize
some pipeline stages.

## Aggregation vs Find

Use find for straightforward document retrieval.

Use aggregation for multi-stage transformations,
grouping and analytical requirements.

## Engineering Considerations

Expensive reporting workloads can compete with
transactional application traffic.

Consider precomputed summaries or dedicated
analytical processing when justified.

## References

- https://www.mongodb.com/docs/manual/aggregation/

[Back to Handbook](../README.md)
