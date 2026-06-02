# Copy vs Sync

## `rclone copy`

`copy` behaves like a merge.

It will:

- copy new files
- skip identical files
- overwrite changed files
- not delete extra files in the destination

Use it when the destination already contains files that must not be deleted.

```bash
rclone copy --progress S3REMOTE:source-bucket/public/static S3REMOTE:destination-bucket/public/static
```

## `rclone sync`

`sync` behaves like a mirror.

It will:

- copy new files
- update changed files
- delete destination files that do not exist in the source

Always run dry-run first:

```bash
rclone sync --dry-run S3REMOTE:source-bucket/public/static/ S3REMOTE:destination-bucket/public/static
```

## Trailing Slash

A trailing slash in the source path is important when you want to copy the contents of a folder rather than create another folder level.

```bash
rclone copy --progress /myfolder/ S3REMOTE:bucket-name/path
```
