# Terraform Examples

This section outlines how I structure Terraform for real environments.
The intent is to show patterns, not to expose any sensitive configuration.

## Structure (Intended)

Examples typically follow this kind of layout:

```text
terraform/
├── modules/
│   ├── network/
│   ├── compute/
│   ├── rds/
│   └── cloudflare/
└── environments/
    ├── lab/
    └── playground/
