# Lab 5.2: AWS Security Services Baseline

## Objective

Deploy AWS-native security services using Terraform to support continuous compliance monitoring and automated evidence collection.

## NIST 800-53 Rev. 5 Control Mapping

| AWS Service | Controls | Implementation |
|---|---|---|
| CloudTrail | AU-2, AU-12 | Event logging and audit record generation |
| CloudTrail | AU-10 | Log-file integrity validation |
| Security Hub | RA-5, SI-4 | Automated security assessments and monitoring |
| AWS Config | CM-2, CM-6, CM-8 | Configuration monitoring and resource inventory. Optional, not deployed. |

## Evidence

Security Hub findings are collected in JSON format and stored in `evidence/lab-5-2/security-hub-findings.json`.

## Results

Security Hub was enabled and subscribed to compliance standards. Initial verification identified a missing AWS Config recorder. Findings collection remains pending.