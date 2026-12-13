# Secure Student Document Management System on AWS

## Project Overview
A secure cloud-based document storage system built using Amazon S3. It organizes student certificates and marksheets while demonstrating AWS security and storage management.

## AWS Services Used
- Amazon S3
- AWS IAM

## Features
- Organized storage using S3 folders.
- Public access blocked for data protection.
- S3 bucket versioning enabled.
- Lifecycle rule for storage class transition.
- IAM-based restricted read-only access.

## Project Structure
```text
student-secure-storage/
└── Student-Documents/
    ├── Certificates/
    └── Marksheets/
```

## Security
- Block Public Access enabled.
- Versioning enabled.
- Custom IAM policy restricting access to the project bucket.

## Learning Outcomes
- AWS S3 bucket management.
- Cloud storage organization.
- IAM permissions and policies.
- Data protection and lifecycle management.

## Future Enhancements
- Static website interface.
- Automated document uploads.
- AWS Lambda integration.

## Author
Swapnila Sarkar
