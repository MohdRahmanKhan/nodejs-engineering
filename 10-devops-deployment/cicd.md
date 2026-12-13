
# Continuous Integration and Continuous Delivery

## Continuous Integration

CI integrates application changes frequently
and validates them through automated checks.

Typical CI stages:
- Dependency installation
- Linting
- Type checking
- Automated testing
- Build verification
- Security checks

## Continuous Delivery

Continuous delivery keeps application changes
in a deployable state.

Production deployment may require approval.

## Continuous Deployment

Automatically deploys eligible changes after
successful validation.

## GitHub Actions

GitHub Actions provides workflow automation.

Core concepts:
- Workflow
- Event
- Job
- Step
- Runner
- Artifact
- Environment

## Generic Backend Pipeline

1. Developer opens a pull request.
2. Automated validation runs.
3. Changes are reviewed.
4. Approved changes are merged.
5. Application artifact or image is built.
6. Staging deployment is validated.
7. Production deployment is approved or triggered.
8. Health and error metrics are monitored.

## Deployment Strategies

Rolling Deployment:
Gradually replaces application instances.

Blue-Green Deployment:
Switches traffic between two environments.

Canary Deployment:
Exposes a new release to a limited portion of traffic.

## Database Migrations

Database changes must remain compatible with
the application deployment strategy.

Consider expand-and-contract migrations for
breaking schema changes.

## Rollback

Maintain a tested recovery strategy.

Application rollback may not reverse database
changes or external business effects.

## Security

- Restrict workflow permissions.
- Protect production environments.
- Use secure secret storage.
- Review third-party workflow dependencies.
- Prefer short-lived deployment credentials.

## References

- https://docs.github.com/actions

[Back to Handbook](../README.md)
