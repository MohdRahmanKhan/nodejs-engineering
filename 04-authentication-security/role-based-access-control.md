
# Role-Based Access Control

## Overview

Role-Based Access Control assigns permissions
to roles and associates users with those roles.

## Core Concepts

User:
An authenticated identity.

Role:
A collection of permissions.

Permission:
Authorization to perform a particular action.

Resource:
The object or data being accessed.

## Generic Permission Model

| Role | Read | Create | Update | Delete |
|---|---|---|---|---|
| Viewer | Yes | No | No | No |
| Editor | Yes | Yes | Yes | No |
| Administrator | Yes | Yes | Yes | Yes |

This is an illustrative permission matrix.

## Authorization Flow

1. Authenticate the request.
2. Identify the requested operation.
3. Resolve the user's effective permissions.
4. Validate resource ownership or tenant scope.
5. Allow or reject the operation.

## Authentication vs Authorization

Authentication establishes identity.

Authorization determines permitted actions.

## Resource-Level Authorization

A role alone may not authorize access to every
resource of the same type.

For example, an editor may only update resources
within an assigned organization.

## Multi-Tenant Security

Every relevant query and mutation must enforce
the appropriate tenant boundary.

Do not trust a tenant identifier supplied by
the client without authorization checks.

## RBAC vs ABAC

RBAC uses role-based permissions.

Attribute-Based Access Control evaluates attributes
such as ownership, department or resource status.

Systems may combine both approaches.

## Best Practices

- Deny access by default.
- Apply least privilege.
- Enforce permissions on the backend.
- Audit sensitive administrative actions.
- Test unauthorized and cross-tenant requests.

## References

- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

[Back to Handbook](../README.md)
