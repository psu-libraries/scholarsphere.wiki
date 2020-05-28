# File Storage

Files deposited to ScholarSphere are uploaded to an AWS S3 bucket (the primary bucket) in us-east-1 (North Virginia). The bucket is replicated to AWS S3 Glacier storage (recovery bucket) in us-west-2 (Oregon). Replication can take up to 24 hours. 

Both the primary bucket and the recovery bucket have [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/dev/Versioning.html) enabled. This means, in part, that deleted files are marked as deleted but they are still recoverable. When versioning is enabled and a file is deleted, the current version of the file is set to a "deletion marker"; the file can be recovered by deleting the deletion marker. 