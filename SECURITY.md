# Security Policy

This repository documents rclone object storage operations. Do not commit real secrets.

## Do Not Commit

- AWS Access Key
- AWS Secret Key
- real bucket names if private
- real object URLs if sensitive
- `rclone.conf`
- service account files
- OAuth tokens
- production logs

## Use Placeholders

```text
S3REMOTE
source-bucket
destination-bucket
bucket-name
/path/to/file.jpg
```
