# Rclone S3 Operations Playbook

A practical playbook for S3-compatible object storage operations using **rclone**.

This repository documents sanitized notes for file upload, bucket/folder size checks, cross-bucket copy, dry-run validation, ACL behavior, `copy` vs `sync`, and IAM Access Key revocation.

> This is a documentation-focused playbook. It does not contain real Access Keys, Secret Keys, bucket names, object URLs, or production configuration.

---

## What This Playbook Covers

- Uploading files to S3-compatible object storage
- Uploading with `--s3-acl public-read`
- Checking bucket and folder size
- Listing remote files
- Copying folders between buckets
- Understanding `copy` vs `sync`
- Using `--dry-run` before destructive operations
- Understanding trailing slash behavior
- Troubleshooting AWS `BucketOwnerEnforced` ACL errors
- Deactivating IAM Access Keys to revoke rclone access

---

## Repository Structure

```text
rclone-s3-operations-playbook/
├── README.md
├── docs/
│   ├── commands.md
│   ├── copy-vs-sync.md
│   ├── acl-and-bucket-policy.md
│   ├── iam-access-revocation.md
│   └── migration-checklist.md
├── SECURITY.md
├── LICENSE
└── .gitignore
```

---

## Quick Examples

Upload one file:

```bash
rclone copy --progress /path/file.jpg S3REMOTE:bucket-name/path
```

Check bucket size:

```bash
rclone size S3REMOTE:bucket-name
```

Dry-run before sync:

```bash
rclone sync --dry-run S3REMOTE:source-bucket/path/ S3REMOTE:destination-bucket/path
```

---

## Skills Demonstrated

- S3-compatible object storage operations
- rclone command usage
- object storage migration thinking
- safe dry-run validation
- ACL vs bucket policy awareness
- IAM Access Key lifecycle awareness
- cloud storage troubleshooting

---

## License

MIT
