# Cachix vs niks3 Comparison

[Cachix](https://www.cachix.org/) is a fully managed Nix binary cache service, while niks3 is a self-hosted solution. This page compares the two approaches.

## Cachix Pricing

| Plan | Storage | Bandwidth | Monthly Cost | Cost/GB |
|------|---------|-----------|--------------|---------|
| **Free** | 5 GiB | Unlimited | €0 | - |
| **Starter** | 50 GiB | Unlimited | €50 (~$53) | €1.00/GB |
| **Standard** | 250 GiB | Unlimited | €90 (~$95) | €0.36/GB |
| **Pro** | 1500 GiB | Unlimited | Contact sales | - |

**Cachix includes**: CloudFlare CDN, managed garbage collection, no server/database maintenance, 14-day trial.

**Source**: [Cachix Pricing](https://www.cachix.org/pricing)

## niks3 + Cloudflare R2 Pricing

For comparison with the same 1TB storage + 10TB egress scenario:

- **niks3 + Cloudflare R2**: ~$15/month (storage only, zero egress fees)
  - Plus: ~$5-10/month for a small VM to run niks3 server
  - Total: **~$20-25/month for 1TB**

## Feature Comparison

| Feature | Cachix | niks3 (Self-Hosted) |
|---------|--------|---------------------|
| **Setup Complexity** | ✅ Zero - just sign up | ⚠️ Moderate - need to configure server, database, S3 |
| **Maintenance** | ✅ Fully managed | ❌ Self-managed (updates, monitoring, GC) |
| **CDN** | ✅ CloudFlare built-in | ✅ Available (R2 has built-in, or add Fastly) |
| **Bandwidth** | ✅ Unlimited | ✅ Unlimited (with R2) or pay-as-you-go |
| **Garbage Collection** | ✅ Automatic | ⚠️ Manual (CLI command or systemd timer) |
| **Storage Scaling** | ⚠️ Fixed tiers (50GB/250GB/1500GB) | ✅ Unlimited, pay-per-GB |
| **Cost (1TB)** | ❌ ~€360/month (extrapolated) | ✅ ~$25/month total |
| **Cost (250GB)** | €90/month (~$95) | ~$20-25/month |
| **Cost (50GB)** | €50/month (~$53) | ~$20-25/month |
| **Control** | ⚠️ Limited | ✅ Full control over infrastructure |
| **Compliance** | ✅ Managed by Cachix | ⚠️ Your responsibility |

## When to Choose Cachix

Choose Cachix if:
- You have a small to medium-sized cache (<250GB)
- You value simplicity and zero operational overhead
- You don't have DevOps/infrastructure expertise
- You want managed garbage collection and monitoring
- The price premium is acceptable for your use case

## When to Choose niks3

Choose niks3 if:
- You have or anticipate large storage needs (>250GB)
- You want full control over your infrastructure
- You already have DevOps capabilities
- You want to minimize costs (70-95% savings over Cachix)
- You need custom GC policies or special configurations

## Cost Savings Examples

### Small Team (50GB storage)

- **Cachix**: €50/month (~$53)
- **niks3 + R2**: ~$20-25/month
- **Savings**: ~$30/month ($360/year)

### Medium Team (250GB storage)

- **Cachix**: €90/month (~$95)
- **niks3 + R2**: ~$20-25/month
- **Savings**: ~$70/month ($840/year)

### Large Team (1TB storage)

- **Cachix**: Would need Pro plan (1500GB) - contact sales, likely €300+/month
- **niks3 + R2**: ~$25/month
- **Savings**: ~$275+/month ($3,300+/year)

## Hybrid Approach

Some organizations use both:
- **Cachix** for CI/CD and development (convenience)
- **niks3** for production deployments (cost efficiency)

This gives you the best of both worlds: developer convenience while keeping infrastructure costs low.

## Migration

Switching between Cachix and niks3 is straightforward:
- Both use standard Nix binary cache protocols
- Nix clients can use multiple caches simultaneously
- You can gradually migrate by running both in parallel
