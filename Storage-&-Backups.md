# File Storage

Files deposited to ScholarSphere are uploaded to an AWS S3 bucket (the primary bucket) in us-east-1 (North Virginia). The primary bucket is replicated to us-west-2 (Oregon). In addition, files are archived (or "transitioned") to AWS S3 Glacier for long-term backup. It can take up to 24 hours for deposited files to be backed up to S3 Glacier storage.


Both the primary bucket and the replication bucket have [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/dev/Versioning.html) enabled. This means, in part, that deleted files are marked as deleted but they are still recoverable. When versioning is enabled and a file is deleted, the current version of the file is set to a "deletion marker"; the file can be recovered by deleting the deletion marker. 

## Backup Requirements

- Files uploaded to ScholarSphere should be retained for a minimum of 30 days (even if they are deleted by the user). 

