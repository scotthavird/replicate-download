# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Serverless AWS solution for automatically downloading and archiving Replicate prediction outputs to S3 before they expire (Replicate deletes outputs after 1 hour).

**Architecture Flow:**
```
Replicate Webhook → Lambda Function URL → Step Functions Express → Lambda Downloader → S3
```

**Tech Stack:** Python 3.11, Terraform, AWS Lambda, Step Functions, S3, WAF, Secrets Manager

## Common Commands

### Development
```bash
# Initial setup (creates terraform.tfvars from example)
make setup

# Format Terraform files
make fmt

# Validate Terraform configuration
make validate
```

### Deployment
```bash
# Initialize Terraform (first time only)
make init

# Preview changes
make plan

# Deploy infrastructure
make apply

# Destroy all resources (with confirmation)
make destroy
```

### Testing & Debugging
```bash
# Test webhook endpoint with sample payload
make test-webhook

# View Lambda logs (interactive selection)
make logs

# Show all Terraform outputs (webhook URL, bucket, etc.)
make outputs

# Open CloudWatch dashboard
make dashboard
```

### Manual Operations
```bash
# View webhook receiver logs
aws logs tail /aws/lambda/replicate-download-webhook-receiver --follow

# View file downloader logs
aws logs tail /aws/lambda/replicate-download-file-downloader --follow

# List Step Functions executions
aws stepfunctions list-executions \
  --state-machine-arn $(cd iac && terraform output -raw step_function_arn)

# List downloaded files
aws s3 ls s3://your-bucket-name/ --recursive
```

## Architecture & Code Structure

### Component Interaction

1. **Webhook Receiver** (`src/webhook-receiver/index.py`):
   - Receives webhooks via Lambda Function URL (no API Gateway)
   - Verifies HMAC-SHA256 signature using webhook secret from Secrets Manager
   - Validates payload (only processes "succeeded" status)
   - Triggers Step Functions workflow with prediction data
   - Returns 401 for invalid signatures, 200 for accepted webhooks

2. **Step Functions Workflow** (`iac/stepfunctions.tf`):
   - Express Workflow type (30x cheaper than Standard)
   - Orchestrates download process with automatic retries
   - Retry logic: 3 attempts with exponential backoff (2s, 4s, 8s)
   - Routes to success/failure states based on download results

3. **File Downloader** (`src/file-downloader/index.py`):
   - Downloads files from Replicate using API token from Secrets Manager
   - Streams content to S3 (no local disk usage)
   - Generates smart S3 keys: `{model-name}/{YYYY}/{MM}/{prediction-id}/{filename}`
   - Creates `metadata.json` with full prediction data and download results
   - Returns success/failure status to Step Functions

### S3 Organization Strategy

Files use a queryable prefix structure that eliminates the need for a database:
```
s3://bucket/
  owner-model-name/
    2025/
      01/
        pred-abc123/
          output-1.png
          output-2.png
          metadata.json
```

This enables queries like:
- All predictions for a model: list by `owner-model-name/` prefix
- Monthly predictions: list by `owner-model-name/2025/01/` prefix
- Specific prediction: get `owner-model-name/2025/01/pred-abc123/metadata.json`

### Security Architecture

**Implemented:**
- **Webhook Signature Verification**: HMAC-SHA256 validation (required for production)
- **AWS WAF**: Rate limiting (100 req/5min per IP) + IP reputation filtering
- **Secrets Management**: API token and webhook secret in Secrets Manager (cached in Lambda for performance)
- **S3 Security**: Versioning enabled, public access blocked, AES256 encryption
- **IAM**: Least-privilege roles (separate roles for webhook receiver vs file downloader)

**Key Security Implementation Details:**
- Signature verification uses timing-safe comparison (`hmac.compare_digest()`)
- Webhook secret is optional (backward compatibility) but logs warnings if disabled
- WAF blocks known malicious IPs and excessive requests automatically
- Secrets are cached in Lambda global scope to avoid repeated Secrets Manager calls

### Terraform Organization

Follows jritsema/terraform-template style (flat structure, not deeply nested modules):
- `main.tf`: Provider and S3 backend configuration
- `lambda.tf`: Lambda functions and CloudWatch log groups
- `function_url.tf`: Lambda Function URL configuration
- `stepfunctions.tf`: Step Functions state machine definition
- `s3.tf`: S3 bucket with versioning, encryption, intelligent-tiering
- `iam.tf`: IAM roles and policies
- `secrets.tf`: Secrets Manager resources
- `waf.tf`: WAF Web ACL with rate limiting
- `cloudwatch.tf`: Dashboards and alarms
- `variables.tf`: Input variables
- `outputs.tf`: Output values

### Lambda Packaging

Lambdas are packaged using Terraform's `archive_file` data source:
- Source: `src/{function-name}/`
- Output: `builds/{function-name}.zip`
- Automatic rebuild on source code hash change
- No external dependencies (uses Python stdlib + boto3)

### Error Handling & Retries

**Step Functions:**
- Retries Lambda errors (ServiceException, AWSLambdaException, etc.)
- 3 max attempts with 2x backoff rate
- Catches all errors and routes to DownloadFailed state

**Lambda Functions:**
- Webhook receiver: Returns appropriate HTTP status codes (200, 400, 401, 500)
- File downloader: Returns detailed results array with per-file success/failure
- Both use structured logging with prediction IDs for traceability

**Idempotency:**
- Execution names include timestamp: `{prediction-id}-{unix-timestamp}`
- S3 uploads are idempotent (same key overwrites)
- Duplicate webhooks are handled gracefully

## Development Guidelines

### Modifying Lambda Functions

When editing Lambda code:
1. Read the existing file first to understand current implementation
2. Preserve security features (signature verification, error handling)
3. Maintain logging format (includes prediction IDs for traceability)
4. Test with `make test-webhook` after deployment
5. Deploy with `make apply` (Terraform detects source code changes)

### Adding Terraform Resources

Follow the existing organization pattern:
- One resource type per file (e.g., all IAM in `iam.tf`)
- Use variables for configurable values
- Add outputs for important ARNs/URLs
- Include tags from `var.tags`
- Add CloudWatch alarms if appropriate

### Security Considerations

**NEVER:**
- Disable webhook signature verification in production
- Store secrets in code or version control
- Skip error logging (needed for security investigations)
- Modify IAM permissions to be overly permissive

**ALWAYS:**
- Use timing-safe comparisons for signature verification
- Log security events (signature failures, unauthorized requests)
- Validate input before processing
- Return appropriate HTTP status codes

### Testing Changes

1. Test locally: Review Terraform plan with `make plan`
2. Deploy to test environment first if available
3. Use `make test-webhook` to validate webhook endpoint
4. Check logs: `make logs` or direct CloudWatch access
5. Verify S3 uploads: `aws s3 ls s3://bucket-name/ --recursive`
6. Monitor CloudWatch dashboard for errors

## Configuration

### Required Variables (terraform.tfvars)

```hcl
storage_bucket_name      = "unique-bucket-name"
replicate_api_token      = "r8_xxxxx"  # From Replicate account
replicate_webhook_secret = "whsec_xxx" # Set in Replicate webhook config
alarm_email              = "alerts@example.com"
```

### Backend Configuration (iac/main.tf)

Update S3 backend before first deployment:
```hcl
backend "s3" {
  bucket = "your-terraform-state-bucket"  # Must exist
  key    = "replicate-download.tfstate"
  region = "us-east-1"
}
```

### Optional Configurations

- `lambda_timeout`: Default 300s (5 minutes) - sufficient for most downloads
- `lambda_memory_size`: Default 512MB - increase for very large files
- `s3_lifecycle_glacier_days`: Default 90 days - set to 0 to disable Glacier archival
- `aws_region`: Default us-east-1

## Cost Optimization

**Current architecture is optimized for low cost:**
- Lambda Function URL instead of API Gateway (saves ~$3.50 per million requests)
- Step Functions Express instead of Standard (30x cheaper)
- S3 Intelligent-Tiering (automatic cost optimization)
- CloudWatch log retention (7-14 days)
- Secrets Manager caching (reduces API calls)

**Expected costs for 50K predictions/month:**
- Lambda: ~$5-10
- Step Functions: ~$0.05
- WAF: ~$5-10
- Secrets Manager: ~$0.80
- CloudWatch: ~$0.50
- S3: Variable based on storage

## Monitoring & Troubleshooting

### CloudWatch Alarms

If `alarm_email` is set, alarms fire for:
- Lambda errors (>5 in 5 minutes)
- Step Functions failures (>3 in 5 minutes)
- WAF blocked requests (>100 in 5 minutes)

### Common Issues

**401 Unauthorized:**
- Check webhook signature verification in CloudWatch logs
- Verify `replicate_webhook_secret` matches Replicate configuration
- Ensure Replicate is sending `webhook-signature` header

**Files not appearing in S3:**
- Check Step Functions execution history
- Review file-downloader logs for download failures
- Verify Replicate API token is valid
- Check if output URLs expired (1 hour limit)

**High costs:**
- Check WAF metrics for blocked requests (potential attack)
- Review Lambda invocation counts
- Enable S3 Glacier archival to reduce storage costs

### Log Analysis

Logs include structured data for debugging:
- Prediction ID in all log messages
- Execution ARN for Step Functions correlation
- S3 keys for uploaded files
- Error stack traces with `exc_info=True`

## Important Files

- `README.md`: User-facing documentation with quick start guide
- `DEPLOYMENT.md`: Step-by-step secure deployment instructions
- `SECURITY_HARDENING.md`: Additional security measures and context
- `Makefile`: Automation for common operations
- `terraform.tfvars.example`: Configuration template

## References

- [Replicate Webhooks](https://replicate.com/docs/webhooks)
- [Replicate API](https://replicate.com/docs/reference/http)
- [AWS Step Functions Express](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-express-synchronous.html)
- [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/settings/backends/s3)
