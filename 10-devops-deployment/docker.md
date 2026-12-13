
# Docker for Node.js Applications

## Overview

Docker packages applications and their dependencies
into container images.

Containers provide consistent execution environments
while sharing the underlying host kernel.

## Core Concepts

Image:
A packaged application filesystem and configuration.

Container:
A running or stopped instance of an image.

Dockerfile:
Instructions for building an image.

Registry:
A service for storing and distributing images.

Volume:
Persistent storage managed independently of
a container's writable layer.

## Container vs Virtual Machine

Containers generally share the host kernel.

Virtual machines run separate guest operating systems
through virtualization.

## Node.js Container Best Practices

- Use a maintained Node.js base image.
- Pin appropriate runtime versions.
- Install dependencies reproducibly.
- Use multi-stage builds where useful.
- Exclude unnecessary files with .dockerignore.
- Run as a non-root user where practical.
- Avoid embedding credentials in images.

## Docker Compose

Docker Compose defines and manages related
containerized services.

A development environment may include:
- Node.js API
- MongoDB
- Redis
- Background worker

## Networking

Containers can communicate through configured
container networks.

Service discovery and port exposure depend on
the deployment environment.

## Persistence

Use appropriate persistent storage for databases.

Application containers should generally avoid
depending on their writable filesystem for
durable business data.

## Production Considerations

- Resource limits
- Health checks
- Graceful shutdown
- Image vulnerability scanning
- Secret management
- Centralized logging

## References

- https://docs.docker.com/

[Back to Handbook](../README.md)
