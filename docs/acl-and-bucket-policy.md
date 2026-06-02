# ACL and Bucket Policy

## Public Read with ACL

```bash
rclone copy --progress /path/file.jpg S3REMOTE:bucket-name/path --s3-acl public-read
```

This can set object ACL during upload if the bucket allows ACL.

## BucketOwnerEnforced Error

Possible error:

```text
InvalidBucketAclWithObjectOwnership:
Bucket cannot have ACLs set with ObjectOwnership's BucketOwnerEnforced setting
```

Meaning:

- the bucket uses `Object Ownership = BucketOwnerEnforced`
- ACLs are disabled
- `--s3-acl public-read` will be rejected
- public access should be configured through Bucket Policy instead

## Practical Rule

```text
If ACL is disabled, use Bucket Policy.
If ACL is enabled, --s3-acl public-read can be used.
```
