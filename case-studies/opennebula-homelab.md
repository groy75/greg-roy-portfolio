# OpenNebula-Based Home Lab on an IBM T7910

## Context

I run a substantial home lab on an Dell T7910 with dual Xeon processors (56 cores total) and 384 GB of RAM.
I wanted a flexible virtualization platform for:

- Testing infrastructure patterns.
- Running multi-VM scenarios.
- Experimenting with automation (Terraform, Ansible, etc.).

## Problem

I needed a platform that:

- Could efficiently use the available CPU and RAM.
- Exposed a usable API and tooling ecosystem.
- Played well with my existing Linux and networking setup.
- Allowed me to model something closer to “real” infrastructure than ad-hoc VMs.

## Constraints & Considerations

- Single physical host (initially) with a Wi-Fi NIC as the primary network.
- Preference for open-source, self-hosted tooling.
- Desire to control placement, templates, and lifecycle of VMs.

## Approach

- Installed **OpenNebula 7.0.1 Community Edition** on Ubuntu 24.04 LTS.
- Configured:
  - KVM as the hypervisor.
  - Datastores for VM images and system disks.
  - Templates for common OSes (e.g., Ubuntu server images).
- Used FireEdge / Sunstone web UI for day-to-day management, complemented by CLI/API where needed.
- Experimented with Terraform providers for OpenNebula to define VMs as code.

## Architecture (High Level)

- 1× physical IBM T7910 host:
  - Ubuntu 24.04 LTS.
  - OpenNebula front-end and hypervisor roles.
- OpenNebula manages:
  - Virtual networks matching my home LAN topology.
  - VM templates for common roles (bastion, app nodes, utility boxes).
- Tied into Cloudflare-based remote access where appropriate (see Cloudflare tunnel case study).

## Outcomes

- A reproducible, multi-VM testbed suitable for experimenting with:
  - Clustered systems.
  - Networking patterns.
  - Configuration management.
- A concrete platform to demonstrate:
  - Virtualization knowledge.
  - Infrastructure automation.
  - Practical capacity planning and resource allocation.

## Links

- Terraform and IaC patterns: see [`../iac-examples/terraform/README.md`](../iac-examples/terraform/README.md).
- Additional notes may live in my other repositories or on my personal site.
