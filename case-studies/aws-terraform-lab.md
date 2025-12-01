# AWS Terraform Lab Environment

## Context

I maintain a personal AWS lab environment to prototype architectures, practice new patterns, and experiment with tools in a safe, isolated context.

My goals for this lab are:

- A realistic, multi-VPC network layout.
- Reproducible provisioning using Terraform.
- Safe, easy teardown when not in use to control costs.

## Problem

I wanted a reusable, version-controlled way to:

- Spin up VPCs, subnets, routing, and security groups.
- Launch EC2 instances and attach them to existing or new RDS instances.
- Experiment with EKS, bastion hosts, and private subnets.
- Keep the environment consistent across iterations and avoid “snowflake” resources.

## Constraints & Considerations

- Low cost: this runs in my personal AWS account.
- Safety: avoid accidentally impacting other resources in the account.
- Clarity: code should be understandable and “CV-readable” for hiring managers.
- Flexibility: easy to add new modules (e.g., EKS, additional services) without breaking the base.

## Approach

- Created a dedicated Terraform state and workspace for the lab account.
- Modeled:
  - A base **network module** (VPC, public/private subnets, route tables, IGW, NAT).
  - A **compute module** encapsulating EC2 instances, security groups, and parameterized instance types.
  - Optional **database integration**, allowing EC2 instances to connect to an existing RDS instance in another VPC via peering.
- Used variables and tfvars files to separate:
  - Global lab settings (region, tags).
  - Environment-specific settings (CIDR blocks, instance sizes, feature flags).

## Architecture (High Level)

- 1× AWS region.
- 1× lab VPC with:
  - Public subnets for bastion / ingress.
  - Private subnets for app instances.
- VPC peering connection to another VPC with an existing RDS instance.
- Security groups to tightly control:
  - SSH and admin access.
  - App-to-DB communication.

## Outcomes

- I can bring up a realistic lab environment with a single `terraform apply`.
- I can tear it down quickly when not needed, avoiding long-running costs.
- The code serves as a demonstrable example of how I structure Terraform modules and environments.

## Links

- IaC structure and examples: see [`../iac-examples/terraform/README.md`](../iac-examples/terraform/README.md).
- Additional AWS-related examples may live in separate repos (e.g., `aws-terraform-lab`, `aws-eks-lab`) linked from my GitHub profile.
