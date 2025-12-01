---

### `iac-examples/ci-cd/README.md`

```markdown
# CI/CD Examples

This section covers how I approach CI/CD for both applications and infrastructure.

## Principles

- Every change goes through version control and a pipeline.
- Pipelines are fast, observable, and predictable.
- Rollback paths are clear (e.g., previous versions, `terraform destroy` in lab, etc.).

## Typical Stages

For **applications**:

1. Lint / static checks
2. Unit tests
3. Build artifacts (e.g., container images)
4. Security / quality checks as appropriate
5. Deploy to staging
6. Deploy to production (with approvals or progressive delivery)

For **infrastructure (Terraform)**:

1. Lint / formatting
2. `terraform init` + `terraform validate`
3. `terraform plan` with output surfaced to reviewers
4. Manual approval for production-impacting changes
5. `terraform apply` with logs retained

## Example Systems

I have used:

- GitHub Actions.
- GitLab CI.
- Other CI platforms as needed.

This directory is intended to document patterns and, over time, may include example YAML files that demonstrate these workflows for both app and infra repositories.
