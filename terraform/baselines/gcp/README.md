# Lab 5.4: GCP Security Services Baseline

## Objective

Implement a GCP security baseline using Terraform, Workload Identity Federation and Data Access audit logging.

## Implementation

- Configured GitHub Actions authentication using OIDC and temporary GCP credentials.
- Scoped federated access to a specific GitHub repository.
- Enabled Data Access audit logging for Cloud Storage, KMS and IAM.
- Defined Organization Policies for uniform bucket access, service account key restrictions and OS Login.

## Evidence

- Successful GitHub Actions WIF authentication.
- `evidence/lab-5-4/iam-policy.json`
- Terraform security baseline configuration.

## Limitations

Organization Policies were designed in code but not deployed because the GCP project does not belong to an Organization.

## Key takeaways

- Workload Identity Federation eliminates the need for persistent service account keys.
- Data Access audit logs are disabled by default for the services covered in this lab and must be explicitly enabled.
- Organization Policies enforce preventive security controls at the API level.