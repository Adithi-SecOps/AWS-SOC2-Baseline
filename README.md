# AWS SOC 2 Security Lab

Learning project built with Terraform in AWS CloudShell (single region).

## Built and tested
- S3 log bucket: public access block, versioning, encryption
- Drift test: console change detected and restored with Terraform
- CloudTrail with log file validation
- StopLogging alert through EventBridge and SNS (about 1 minute), T1685.002

## Limitations
Not a SOC 2 audit. Other regions are not covered.
