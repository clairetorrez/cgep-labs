# Lab 4.4: Evidence Management and Chain of Custody

## Objective

Extend the GRC pipeline with keyless cryptographic signing, immutable evidence storage, and automated chain-of-custody verification.

## Implementation

- Integrated Cosign with GitHub Actions using OIDC authentication.
- Automated evidence hashing, signing, and upload to an AWS S3 evidence vault.
- Preserved signed evidence even when compliance checks failed.
- Developed an automated evidence verification script.

## Chain of Custody

| Property | Evidence |
|---|---|
| Authenticity | Cosign signature and GitHub OIDC identity |
| Integrity | SHA-256 hash verification |
| Timeliness | Rekor transparency log timestamp |
| Preservation | S3 Object Lock and versioning |

## Validation Results

- GitHub Actions run: 49071679572
- Evidence signing and upload: Successful
- Chain-of-custody verification: CHAIN INTACT
- Tamper test: SHA-256 mismatch detected
- Compliance gate: Correctly rejected noncompliant infrastructure

## Outcome

Demonstrated an automated evidence pipeline that produces signed, timestamped, and verifiable audit evidence regardless of compliance gate results.