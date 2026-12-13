
# API Versioning and Pagination

## API Versioning

Versioning helps evolve APIs while maintaining
compatibility with existing consumers.

## Versioning Strategies

### URI Versioning

Example:
GET /api/v1/products

Advantages:
- Explicit version
- Easy routing
- Simple documentation

### Header Versioning

Clients specify versions through request headers.

Advantages:
- Stable resource URLs
- Flexible negotiation

Trade-off:
- Increased client and infrastructure complexity

## Backward Compatibility

Avoid unnecessary breaking changes.

Potential breaking changes:
- Removing response fields
- Changing field types
- Changing authentication requirements
- Changing existing field semantics

## Pagination

Pagination limits the amount of data returned
in a single request.

### Offset Pagination

Example:
GET /products?page=2&limit=20

Advantages:
- Simple implementation
- Supports direct page navigation

Limitations:
- Expensive large offsets
- Inconsistent pages during concurrent changes

### Cursor Pagination

Uses a continuation cursor based on a stable
ordering.

Advantages:
- Efficient traversal with suitable indexes
- Better behavior for frequently changing collections

Limitations:
- More complex implementation
- Limited direct page navigation

## Stable Ordering

Use deterministic sorting and a unique tie-breaker.

For example:
Creation timestamp followed by resource identifier.

## Filtering and Sorting

- Allowlist supported fields.
- Validate query parameters.
- Limit maximum page size.
- Use appropriate database indexes.

## Response Metadata

Consider including:
- Next cursor
- Has more records
- Page size
- Total count when practical

Total counts can be expensive for large queries.

[Back to Handbook](../README.md)
