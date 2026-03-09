# AWS S3 Upload Notification using SNS

This project demonstrates how to send email notifications when a file is uploaded to an S3 bucket using Amazon SNS.

## AWS Services Used
- Amazon S3
- Amazon SNS

## Architecture
S3 → SNS → Email Notification

## Workflow
1. Created SNS Topic
2. Subscribed Email
3. Created S3 Bucket
4. Configured Event Notification
5. SNS sends email when file is uploaded

## Result
Whenever a new file is uploaded to the S3 bucket, an instant email notification is sent.
