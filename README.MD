Tech Force Project

I'm assigned to a legacy agency system — a public-facing form intake API (think: benefits applications, license renewals, whatever) that's been running on a single EC2 box with no monitoring, manual deploys, and an S3 bucket nobody locked down properly. Your first ticket: containerize it, get it on ECS, write the Terraform so it's repeatable, lock down the S3 bucket, and wire up Splunk so ops can actually see what's happening.

See CONTRACT.md for the API spec