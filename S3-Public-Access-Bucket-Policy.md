## Bucket Policy
Enable public read access and add the following policy to the bucket. Replace `bucket_name` with the actual bucket name.

```
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicRead",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::bucket_name/*"
        }
    ]
}
```

## IAM User Policy

The following permissions are required for an IAM user to upload to an S3 Bucket. Limit the bucket permissions only to the required bucket and for object permissions, allow for any object.
- s3:ListBucket
- s3:GetBucketLocation
- s3:PutObject
- s3:PutObjectAcl
- s3:GetObject
- s3:GetObjectAcl
- s3:DeleteObject


## Required Details
```
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=
AWS_BUCKET=
```