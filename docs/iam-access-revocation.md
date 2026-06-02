# IAM Access Revocation

Rclone access to AWS S3 depends on IAM credentials:

- IAM User
- Access Key
- Secret Key

## Key Insight

Deleting a bucket does not deactivate the Access Key.

If the Access Key is still active, rclone can still authenticate to AWS, although listing or accessing a deleted bucket may fail.

## Safer Revocation

To stop rclone access:

1. Open IAM
2. Select the IAM User used by rclone
3. Deactivate the Access Key
4. Test rclone access again

After deactivation, rclone access should fail.

## Why Deactivate Instead of Delete User?

- reversible
- safer during migration
- does not remove the IAM User configuration
- useful for temporary access revocation
