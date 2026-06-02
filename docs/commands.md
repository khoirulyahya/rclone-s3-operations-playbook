# Rclone Commands

## Upload One File

```bash
rclone copy --progress /path/file.jpg S3REMOTE:bucket-name/path
```

## Upload One File with Public ACL

```bash
rclone copy --progress /path/file.jpg S3REMOTE:bucket-name/path --s3-acl public-read
```

This only works if the bucket allows ACL usage.

## Check Bucket Size

```bash
rclone size S3REMOTE:bucket-name
```

## Check Folder / Prefix Size

```bash
rclone size S3REMOTE:bucket-name/folder-name
```

## List Files

```bash
rclone ls S3REMOTE:bucket-name/path
```

## Calculate Size from `rclone ls`

```bash
rclone ls S3REMOTE:bucket-name/path | awk '{total += $1} END {print total/1024/1024 " MB"}'
```

## Upload Multiple Files with Wildcard

```bash
rclone copy --progress *.jpg S3REMOTE:bucket-name/path --s3-acl public-read
```

Note: wildcard expansion depends on the shell.
