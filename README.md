# CGEP Labs

I’m working through the GRC Engineering Club’s CGEP labs in this repository. I add implementations and supporting evidence as I complete each lab.

## Lab 2.3 First Compliant Resource

This Terraform configuration provisions secure AWS S3 storage and generates machine-readable evidence mapped to NIST 800-53 security controls.

### Status

Lab implementation and evidence collection complete.

### Security controls

| Control | Implementation |
|---|---|
| SC-28 | AES-256 encryption at rest |
| AC-3 | Public access restrictions |
| AU-3 | Server access logging |
| AU-6 | Dedicated log storage |
| CM-6 | Configuration settings, versioning, and tagging |

### Usage

Prerequisites: Terraform 1.6 or later, AWS CLI, and AWS credentials.

```bash
terraform init
terraform validate
terraform plan -out=tfplan -var="project_name=cgep-lab" -var="environment=dev"
terraform apply tfplan
```

Run these commands from the `terraform/primitives/compliant-s3` directory.

### Evidence

- [Terraform configuration](terraform/primitives/compliant-s3/)
- [Terraform plan](evidence/lab-2-3/plan.json)
- [Terraform state](evidence/lab-2-3/state.json)

### Documentation

- [GRC Engineering Club lab guide](https://github.com/GRCEngClub/cgep-labs/blob/main/guides/02_03_first_compliant_resource.md)

## Maintainer

[Claire Torrez](https://github.com/clairetorrez)
