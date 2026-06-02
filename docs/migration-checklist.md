# Migration Checklist

## Before Migration

- [ ] Confirm source bucket/path
- [ ] Confirm destination bucket/path
- [ ] Check source size with `rclone size`
- [ ] Check destination size if it already exists
- [ ] Decide whether to use `copy` or `sync`

## Choose the Right Command

Use `copy` if:

- destination already has files
- destination files must not be deleted
- you want to merge missing files

Use `sync` if:

- destination must mirror source exactly
- deleting extra destination files is acceptable

## Safety

- [ ] Run `--dry-run`
- [ ] Check trailing slash behavior
- [ ] Check ACL / Bucket Policy requirements
- [ ] Verify public access if needed
- [ ] Verify object count and size after transfer
