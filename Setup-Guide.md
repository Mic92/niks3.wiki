# niks3 Setup Guide

Complete instructions for setting up niks3 on NixOS.

## Prerequisites

- NixOS system (or Nix with flakes enabled)
- S3-compatible storage - see [S3 Provider Comparison](S3-Provider-Comparison) for recommendations
- PostgreSQL database (automatically configured on NixOS)
- Nix signing keys

## Quick Start

For most users, we recommend **Cloudflare R2** as it offers the best combination of performance and cost. See the [S3 Provider Comparison](S3-Provider-Comparison) page for alternatives.

## NixOS Module Configuration

```nix
{
  services.niks3 = {
    enable = true;
    httpAddr = "127.0.0.1:5751";

    # S3 configuration
    s3 = {
      endpoint = "s3.amazonaws.com";  # or your S3-compatible endpoint
      bucket = "my-nix-cache";
      useSSL = true;
      accessKeyFile = "/run/secrets/s3-access-key";
      secretKeyFile = "/run/secrets/s3-secret-key";
    };

    # API authentication token (minimum 36 characters)
    apiTokenFile = "/run/secrets/niks3-api-token";

    # Signing keys for NAR signing
    signKeyFiles = [ "/run/secrets/niks3-signing-key" ];

    # Public cache URL (optional) - if exposed via https
    # Generates a landing page with usage instructions and public keys
    # cacheUrl = "https://cache.example.com";

    # Nginx reverse proxy (optional)
    nginx = {
      enable = true;
      # Domain for the niks3 server, not for the binary cache.
      # This is used by `niks3 push`
      domain = "niks3.example.com";
      # enableACME = true;      # default
      # forceSSL = true;        # default
    };
  };
}
```

## Generating Signing Keys

Generate a signing key pair:

```bash
# Generate secret key
nix key generate-secret --key-name my-cache-1 > /run/secrets/niks3-signing-key

# Extract public key
nix key convert-secret-to-public < /run/secrets/niks3-signing-key
# Output: my-cache-1:base64encodedpublickey...
```

Configure Nix clients to trust the public key:

```nix
{
  nix.settings.trusted-public-keys = [
    "my-cache-1:base64encodedpublickey..."
  ];
}
```

## Client Usage

### Pushing Store Paths

```bash
export NIKS3_SERVER_URL=http://server:5751
export NIKS3_AUTH_TOKEN_FILE=/path/to/token-file

niks3 push /nix/store/...-package-name
```

The push operation uploads:

- NAR (compressed with zstd)
- Signed narinfo
- Build logs (if available)
- Realisation info for content-addressed derivations

### Pulling from Cache

Use Nix's native S3 support:

```bash
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key

nix copy --from 's3://my-nix-cache?endpoint=http://localhost:9000&region=us-east-1' \
         /nix/store/...-package-name
```

Signatures are verified automatically using configured trusted public keys.

### Viewing Build Logs

```bash
nix log --store 's3://my-nix-cache?endpoint=http://localhost:9000&region=us-east-1' \
        /nix/store/...-package-name
```

## Garbage Collection

niks3 implements reference-tracking garbage collection to clean up old closures and unreachable objects from the cache.

### Running Garbage Collection

```bash
export NIKS3_SERVER_URL=http://server:5751
export NIKS3_AUTH_TOKEN_FILE=/path/to/token-file

# Delete closures older than 30 days
niks3 gc --older-than=720h
```

The GC process runs in three phases:

1. **Clean up failed uploads**: Removes incomplete uploads older than `--failed-uploads-older-than` (default: 6h)
2. **Delete old closures**: Removes closures older than `--older-than`
3. **Mark and delete orphaned objects**: Marks unreachable objects, then deletes them after a grace period

### Statistics Output

The GC command logs detailed statistics:

```
INFO Starting garbage collection older-than=720h failed-uploads-older-than=6h force=false
INFO Garbage collection completed successfully failed-uploads-deleted=5 old-closures-deleted=142 objects-marked-for-deletion=1523 objects-deleted-after-grace-period=1520 objects-failed-to-delete=3
```

Statistics explained:

- **failed-uploads-deleted**: Number of incomplete/failed uploads cleaned up
- **old-closures-deleted**: Number of closures older than the threshold that were removed
- **objects-marked-for-deletion**: Number of unreachable objects marked as deleted (first phase)
- **objects-deleted-after-grace-period**: Number of objects actually removed from S3 and database after the grace period
- **objects-failed-to-delete**: Number of objects that couldn't be deleted from S3 and were marked active again

### Grace Period

The grace period (default: same as `--failed-uploads-older-than`) prevents race conditions during concurrent uploads. Objects are marked for deletion first, then deleted only after the grace period has elapsed. This ensures that objects from in-flight uploads are not prematurely deleted.

### Force Mode (Dangerous)

```bash
# WARNING: Immediate deletion without grace period
niks3 gc --older-than=720h --force
```

Force mode bypasses the grace period and deletes objects immediately. **Only use this when no uploads are in progress**, as it may delete objects that are currently being uploaded or referenced.

### Automatic Garbage Collection (NixOS Module)

The NixOS module includes automatic garbage collection via a systemd timer:

```nix
{
  services.niks3 = {
    enable = true;
    # ... other configuration ...

    gc = {
      enable = true;                      # Default: true
      olderThan = "720h";                 # 30 days (default)
      failedUploadsOlderThan = "6h";      # 6 hours (default)
      schedule = "daily";                 # Run at midnight daily (default)
      randomizedDelaySec = 1800;          # Add 0-30 min random delay (default)
    };
  };
}
```

**Options:**

- `gc.enable`: Enable/disable automatic garbage collection (default: `true`)
- `gc.olderThan`: How old closures must be before deletion (default: `"720h"` = 30 days)
  - Examples: `"168h"` (7 days), `"2160h"` (90 days)
- `gc.failedUploadsOlderThan`: How old failed uploads must be before cleanup (default: `"6h"` = 6 hours)
  - Examples: `"12h"` (12 hours), `"24h"` (1 day)
- `gc.schedule`: When to run GC in systemd calendar format (default: `"daily"`)
  - Examples: `"weekly"`, `"*-*-* 02:00:00"` (daily at 2 AM), `"Sun *-*-* 03:00:00"` (Sundays at 3 AM)
- `gc.randomizedDelaySec`: Random delay in seconds before starting (default: `1800` = 30 minutes)
  - Helps distribute load across multiple instances

The automatic GC runs as a systemd service (`niks3-gc.service`) triggered by a timer (`niks3-gc.timer`). View logs with:

```bash
# View GC service logs
journalctl -u niks3-gc.service

# Check next scheduled run
systemctl list-timers niks3-gc.timer

# Run GC manually
systemctl start niks3-gc.service
```

## Provider-Specific Configuration Examples

### Cloudflare R2

```nix
{
  services.niks3.s3 = {
    endpoint = "https://<account-id>.r2.cloudflarestorage.com";
    bucket = "nix-cache";
    region = "auto";  # R2 uses "auto" for region
    useSSL = true;
    accessKeyFile = "/run/secrets/r2-access-key";
    secretKeyFile = "/run/secrets/r2-secret-key";
  };
}
```

### Backblaze B2

```nix
{
  services.niks3.s3 = {
    endpoint = "s3.eu-central-003.backblazeb2.com";
    bucket = "my-nix-cache";
    region = "eu-central-003";
    useSSL = true;
    accessKeyFile = "/run/secrets/b2-key-id";
    secretKeyFile = "/run/secrets/b2-application-key";
  };
}
```

**Note**: Backblaze B2 requires a CDN (like Fastly) to set Content-Encoding headers. See the [clan-infra example](https://git.clan.lol/clan/clan-infra/src/branch/main/modules/terranix/cache-new.nix).

### AWS S3

```nix
{
  services.niks3.s3 = {
    endpoint = "s3.us-east-1.amazonaws.com";
    bucket = "my-nix-cache";
    region = "us-east-1";
    useSSL = true;
    accessKeyFile = "/run/secrets/aws-access-key";
    secretKeyFile = "/run/secrets/aws-secret-key";
  };
}
```

## Troubleshooting

### Permission Issues

Ensure your S3 credentials have the following permissions:
- `s3:PutObject`
- `s3:GetObject`
- `s3:DeleteObject`
- `s3:ListBucket`

### Database Connection

The PostgreSQL database is automatically configured by the NixOS module. If you encounter issues, check:

```bash
systemctl status postgresql
journalctl -u niks3
```

### Network Issues

Test S3 connectivity:

```bash
# Using AWS CLI
aws s3 ls s3://your-bucket --endpoint-url=https://your-endpoint

# Using curl
curl -I https://your-bucket.your-endpoint/
```
