# niks3 Wiki

Welcome to the niks3 documentation wiki!

## Documentation

- **[Setup Guide](Setup-Guide)** - Complete setup instructions for niks3
- **[Authentication](Authentication)** - Client-side token sources: file, script, OIDC refresh and interactive device login
- **[Auto-Upload](Auto-Upload)** - Automatic uploads via post-build-hook with persistent queue
- **[Content-Addressed Derivations](Content-Addressed-Derivations)** - Pushing and substituting realisations of CA derivations
- **[Pinning](Pinning)** - Create named references to protect store paths from garbage collection
- **[Streaming Push](Streaming-Push)** - `niks3 push --stdin` for long-running producers
- **[Scheduler Lock](Scheduler-Lock)** - Electing the nix-grpc-store build farm scheduler
- **[OIDC](OIDC)** - OIDC authentication for CI/CD systems
- **[mTLS](mTLS)** - Client certificate authentication via reverse proxy
- **[GitHub Actions](GitHub-Actions)** - Using niks3 with GitHub Actions
- **[GitLab CI](GitLab-CI)** - Using niks3 with GitLab CI
- **[Kubernetes](Kubernetes)** - Helm chart, Postgres/S3 wiring, pushing from pods via service account tokens
- **[External Signers](External-Signers)** - Keep the signing key in OpenBao, Vault or an HSM instead of a key file
- **[Private S3 Buckets](Private-S3-Buckets)** - Built-in read proxy for serving a private S3 bucket
- **[Monitoring](Monitoring)** - Prometheus metrics exposed at `/metrics`
- **[S3 Provider Comparison](S3-Provider-Comparison)** - Detailed pricing and performance comparison of S3-compatible providers
- **[Cachix Comparison](Cachix-Comparison)** - Comparing managed Cachix vs self-hosted niks3

## Quick Links

- [Main Repository](https://github.com/Mic92/niks3)
- [README](https://github.com/Mic92/niks3#readme)
- [Real-World Deployments](https://github.com/Mic92/niks3#real-world-deployments)

## Contributing

If you have experience with niks3 or tested it with different S3 providers, please contribute your findings by opening a PR or issue!
