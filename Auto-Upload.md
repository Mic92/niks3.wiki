# Automatic Upload (Post-Build-Hook)


niks3 can automatically upload every build to your binary cache using Nix's [post-build-hook](https://nix.dev/manual/nix/latest/command-ref/conf-file.html#conf-post-build-hook) mechanism. Builds are queued in a local SQLite database and uploaded in the background, so the build itself is never blocked.

## Architecture

```mermaid
flowchart LR
    nix["Nix build"]
    send["niks3-hook send<br/><i>(post-build-hook)</i>"]
    serve["niks3-hook serve"]
    db[("SQLite<br/>queue")]
    server["niks3 server"]
    s3[("S3")]

    nix -- "OUT_PATHS" --> send
    send -- "unix socket<br/>JSON + ack" --> serve
    serve -- "enqueue" --> db
    db -- "fetch batch" --> serve
    serve -- "upload NAR,<br/>narinfo, logs" --> server
    server -- "presigned URLs" --> serve
    serve -- "PUT objects" --> s3

    style send fill:#f5f5f5,stroke:#999
    style serve fill:#e8f4e8,stroke:#4a4
    style db fill:#fff3e0,stroke:#f90
```

`niks3-hook` is a single binary with two subcommands:

- **`niks3-hook send`** — Called by Nix after each build. Connects to a unix socket, sends store paths, waits for an acknowledgement, then exits. Always exits 0 to avoid affecting builds; errors are logged to stderr.
- **`niks3-hook serve`** — Long-running daemon. Accepts store paths over the unix socket, persists them to a SQLite queue, acknowledges the sender, and uploads to the niks3 server in the background.

## Key properties

- **Crash-safe**: Paths are persisted to SQLite (WAL mode) before acknowledgement. Surviving restarts, the daemon picks up where it left off.
- **Non-blocking**: The post-build-hook returns as soon as paths are queued — it doesn't wait for the upload to finish.
- **Deduplicated**: Duplicate paths are silently ignored via primary key constraint.
- **Backoff on failure**: Upload failures trigger exponential backoff (1s → 2s → ... → 15 min cap), resetting on success. The daemon never exits due to upload errors.
- **GC-aware**: Paths that were garbage-collected locally between queueing and upload are detected and removed from the queue. Enable `retainPaths` to prevent this instead (see [Retaining queued paths](#retaining-queued-paths)).
- **Socket activation** (NixOS): systemd starts the daemon on the first build and stops it after an idle timeout, avoiding a permanently running service. On Darwin, launchd keeps the daemon running instead.

Modules are provided for both NixOS and nix-darwin. Both expose the same `services.niks3-auto-upload` options.

## NixOS Module

```nix
{
  imports = [ niks3.nixosModules.niks3-auto-upload ];

  services.niks3-auto-upload = {
    enable = true;
    serverUrl = "https://niks3.example.com";
    authTokenFile = "/run/secrets/niks3-auth-token";
  };
}
```

This configures:
- A systemd socket (`niks3-auto-upload.socket`) listening for connections
- A systemd service (`niks3-auto-upload.service`) that runs `niks3-hook serve`
- Nix's `post-build-hook` pointing to a wrapper that calls `niks3-hook send`

## Darwin Module (nix-darwin)

```nix
{
  imports = [ niks3.darwinModules.niks3-auto-upload ];

  services.niks3-auto-upload = {
    enable = true;
    serverUrl = "https://niks3.example.com";
    authTokenFile = "/run/secrets/niks3-auth-token";
  };
}
```

This configures:
- A launchd daemon (`niks3-auto-upload`) that runs `niks3-hook serve` (RunAtLoad + KeepAlive)
- Nix's `post-build-hook` pointing to a wrapper that calls `niks3-hook send`

Differences from NixOS:

- No socket activation: launchd keeps the daemon running, so `idleExitTimeout` defaults to `0`.
- The socket defaults to `/var/lib/niks3-hook/upload-to-cache.sock` (state dir created by the daemon) instead of `/run/niks3/`.
- Logs go to `/var/log/niks3-auto-upload.log` and `/var/log/niks3-auto-upload.err` instead of the journal.
- The auth token and mTLS key files must be readable by root (the daemon runs as root).

## Options

Shared by both modules unless noted.

| Option | Default | Description |
|--------|---------|-------------|
| `enable` | `false` | Enable automatic upload |
| `package` | `niks3-hook` | The niks3-hook package to use |
| `serverUrl` | — | URL of the niks3 server (required) |
| `authTokenFile` | — | Path to file containing the auth token (required) |
| `socketPath` | `/run/niks3/upload-to-cache.sock` (NixOS), `/var/lib/niks3-hook/upload-to-cache.sock` (Darwin) | Unix socket path |
| `batchSize` | `50` | Paths per upload batch |
| `idleExitTimeout` | `60` (NixOS), `0` (Darwin) | Seconds of idle time before the daemon exits (0 to disable) |
| `maxConcurrentUploads` | `30` | Maximum concurrent NAR uploads |
| `retainPaths` | `false` | Add a GC root for each queued path until it is uploaded |
| `verifyS3Integrity` | `false` | Verify S3 objects exist before skipping upload |
| `debug` | `false` | Enable debug logging |
| `mtls.enable` | `false` | Enable mTLS client authentication |
| `mtls.clientCert` | — | Path to client certificate (required if `mtls.enable`) |
| `mtls.clientKey` | — | Path to client private key (required if `mtls.enable`) |
| `mtls.caCert` | `null` | CA certificate for server verification (optional) |

## Retaining queued paths

By default a queued path can be garbage-collected before it is uploaded. The daemon then drops it from the queue and it never reaches the cache. Set `retainPaths = true` (or pass `--retain-paths` to `niks3-hook serve`) to prevent this.

The daemon then adds an indirect Nix GC root for every path before it acknowledges the post-build-hook. The root also protects the path's dependencies. It is removed once the path leaves the queue. That happens after a successful upload or when the path is skipped by the size policy. Failed uploads keep their root and are retried.

Roots live next to the queue database in `<db-path>.roots` (`/var/lib/niks3-hook/upload-queue.db.roots` with the modules). On startup the daemon recreates roots for pending entries and removes roots without a queue entry. It refuses to start if the directory contains anything it did not create.

Things to keep in mind:

- There is no size limit. While the server is unreachable, every build stays on disk. Monitor free space.
- Only output paths are accepted, not derivations or installables.
- `nix-store` must reach the same store as the builds, normally through the nix-daemon.
- To turn retention off again: stop producing builds, let the queue drain, stop the daemon, then remove the empty roots directory. The daemon refuses to start without `--retain-paths` while that directory exists.

## Secrets

The auth token file should contain the same API token used by `niks3 push`. Use a runtime path from your secrets manager:

```nix
{
  # With sops-nix
  sops.secrets.niks3-auth-token = {};
  services.niks3-auto-upload.authTokenFile = config.sops.secrets.niks3-auth-token.path;
}
```

## mTLS

If the niks3 server sits behind an mTLS-terminating reverse proxy (e.g.
nginx with `ssl_verify_client on`), `niks3-hook` can present a client
certificate. This can be combined with, or used instead of, the bearer-token
auth.

```nix
{
  services.niks3-auto-upload = {
    enable = true;
    serverUrl = "https://niks3.example.com";
    authTokenFile = config.sops.secrets.niks3-auth-token.path;
    mtls = {
      enable = true;
      clientCert = config.sops.secrets."niks3/client.crt".path;
      clientKey = config.sops.secrets."niks3/client.key".path;
      # Optional: pin a custom CA instead of the system trust store.
      caCert = config.sops.secrets."niks3/ca.crt".path;
    };
  };
}
```

Like `authTokenFile`, the certificate paths must be runtime paths (sops-nix,
agenix, etc.), not Nix store paths — keys would otherwise be world-readable.

Nix can use the same client certificate when fetching from the cache by
appending `tls-certificate` and `tls-private-key` to the substituter URL
(requires Nix ≥ 2.34):

```
substituters = https://cache.example.com?tls-certificate=/path/to/client.crt&tls-private-key=/path/to/client.key
```

`niks3 push` and `niks3 gc` also accept `--client-cert`, `--client-key`, and
`--ca-cert`.

## Manual setup (without NixOS module)

### 1. Start the daemon

```bash
niks3-hook serve \
  --server-url https://niks3.example.com \
  --auth-token-path /path/to/token \
  --socket /run/niks3/upload-to-cache.sock \
  --db-path /var/lib/niks3-hook/upload-queue.db
```

For mTLS, add `--client-cert`, `--client-key`, and optionally `--ca-cert`:

```bash
niks3-hook serve \
  --server-url https://niks3.example.com \
  --auth-token-path /path/to/token \
  --client-cert /path/to/client.crt \
  --client-key /path/to/client.key \
  --ca-cert /path/to/ca.crt
```

### 2. Configure the post-build-hook

Create a script:

```bash
#!/bin/sh
exec niks3-hook send --socket /run/niks3/upload-to-cache.sock
```

Add to `nix.conf`:

```
post-build-hook = /path/to/script
```

The hook reads the `OUT_PATHS` environment variable (set by Nix) to know which paths to upload.

## Monitoring

The daemon logs to stderr.

On NixOS (systemd journal):

```bash
# Follow the daemon logs
journalctl -fu niks3-auto-upload.service

# Check socket status
systemctl status niks3-auto-upload.socket

# Check if the daemon is running or idle-exited
systemctl status niks3-auto-upload.service
```

On Darwin:

```bash
# Follow the daemon logs
tail -f /var/log/niks3-auto-upload.err

# Check the daemon status
sudo launchctl print system/org.nixos.niks3-auto-upload
```

The daemon periodically logs queue status when paths are pending:

```
INFO Upload queue status pending=42
INFO Uploading batch count=50
```

## Troubleshooting

### Builds show "niks3-hook send: connecting to socket: ..." in stderr

The daemon isn't running.

On NixOS, check that the socket is active:

```bash
systemctl status niks3-auto-upload.socket
```

If the socket exists but the service keeps crashing, check the journal:

```bash
journalctl -u niks3-auto-upload.service --no-pager -n 50
```

On Darwin, check the daemon and its error log:

```bash
sudo launchctl print system/org.nixos.niks3-auto-upload
tail -n 50 /var/log/niks3-auto-upload.err
```

### Paths aren't being uploaded

Check the queue database:

```bash
sqlite3 /var/lib/niks3-hook/upload-queue.db 'SELECT COUNT(*) FROM upload_queue'
```

If the count is growing, the upload worker may be in backoff due to server errors. Check the logs for upload failures.

### Clearing the queue

If you need to discard all pending uploads, stop the daemon
(`systemctl stop niks3-auto-upload.service` on NixOS,
`sudo launchctl bootout system/org.nixos.niks3-auto-upload` on Darwin), then:

```bash
sqlite3 /var/lib/niks3-hook/upload-queue.db 'DELETE FROM upload_queue'
```

The daemon will pick up new paths normally on the next build.

With `retainPaths`, the roots are cleaned up on the next daemon start because their queue entries are gone.
