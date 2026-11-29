# Smart Lost & Found System on AWS

A cloud-based lost-and-found platform that shows how core AWS services work together: static website hosting, object storage, access control, serverless processing and monitoring.

## Architecture

```
User -> S3 Static Website -> S3 Lost & Found Bucket -> Object Upload
     -> S3 Event Trigger -> AWS Lambda -> CloudWatch Logs

EC2 --(AWS CLI)--> S3        IAM --(access control)--> AWS resources
```

| Service | Role in the project |
|---------|---------------------|
| **Amazon S3** | Hosts the website; bucket `smart-lost-found-2026` with `lost-items/` and `found-items/` folders |
| **Amazon EC2** | Accesses and manages the bucket with the AWS CLI over SSH |
| **AWS IAM** | Admin and User groups; an EC2 role for S3 access; least-privilege policies |
| **AWS Lambda** | `lost-found-s3-processor` (Python) runs on every new upload |
| **Amazon CloudWatch** | Logs and verifies Lambda executions |

## What was built and tested

1. Created the S3 bucket, configured Block Public Access and a bucket policy, and hosted the site with a custom 404 page.
2. Launched an EC2 instance, attached the `SmartLostFound-EC2-S3-Role` IAM role, connected by SSH and uploaded/listed objects with the AWS CLI.
3. Created IAM groups. The limited user could list, read and upload, and was **denied** when trying to delete objects.
4. Added an S3 trigger for the Lambda function; an upload produced S3 event logs in CloudWatch.

![Website home](images/website-home.png)

![Custom 404 page](images/website-404.png)

## Documentation

Full report with all console screenshots: [`docs/Smart_Lost_and_Found_AWS_Report.docx`](docs/Smart_Lost_and_Found_AWS_Report.docx)

## Code

Add the website files as `website/index.html` and `website/404.html`, and the function as `lambda/lambda_function.py`.

## Security note

Console screenshots can reveal account IDs, IP addresses and ARNs. Check them before sharing publicly, and never commit access keys.
