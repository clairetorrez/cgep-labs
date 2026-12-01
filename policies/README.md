# Lab 3.3 Rego policies

| Policy file | Control | Severity | Remediation |
| --- | --- | --- | --- |
| sc28_encryption.rego | SC-28 | High | Add a bucket encryption block that references a customer-managed KMS key. |
| ac3_no_public.rego | AC-3 | Critical | Enforce uniform bucket-level access and public access prevention. Restrict or remove public SSH and RDP rules. |
| cm6_required_tags.rego | CM-6 | Medium | Add the project, environment, managed_by, and compliance_scope labels. |
