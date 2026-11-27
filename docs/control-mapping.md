# SOC 2 control mapping (indicative, not an audit)

| Criterion | Control | Test | Result | Evidence |
|---|---|---|---|---|
| CC6.1 | S3 encryption (AES256) | get-bucket-encryption | Pass | Output showed SSEAlgorithm: AES256 |
| CC6.1, CC6.6 | S3 public access block | get-public-access-block | Pass | All 4 public access settings were true |
| CC7.1 | Drift detection with Terraform | Suspended versioning, ran plan | Pass | Plan showed 1 to change; apply restored it; next plan showed No changes |
| CC7.2 | CloudTrail logging | get-trail-status | Pass | Log and digest files delivered |
| CC7.2, CC7.3 | StopLogging alert | Stopped and restarted trail | Pass | StopLogging email received in about 1 minute |
| CC8.1 | Infrastructure as code in Git | Commit history | Partial | No pull request review yet |

## Gaps
- Drift detection is manual (requires running terraform plan)
- Alert covers CloudTrail tampering only
- Tests performed once, on 27 November 2026
