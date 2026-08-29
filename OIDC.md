# OIDC Authentication

niks3 supports OIDC authentication for CI/CD systems like GitHub Actions and GitLab CI, allowing secure token-based authentication without static secrets.

## Configuration File

Create a JSON configuration file:

```json
{
  "providers": {
    "github": {
      "issuer": "https://token.actions.githubusercontent.com",
      "audience": "https://niks3.example.com",
      "bound_claims": {
        "repository_owner": ["myorg"]
      },
      "bound_subject": ["repo:myorg/*:*"]
    }
  }
}
```

**Options:**

- `issuer`: OIDC provider URL (required unless `bearer_token_file` is set)
- `audience`: Expected audience claim - typically your niks3 server URL (required)
- `bound_claims`: Claims that must match (optional, supports glob patterns with `*` and `?`)
- `bound_subject`: Subject patterns that must match (optional, supports glob patterns)
- `scopes`: What matching tokens may do: `read` (gated read proxy), `write` (upload, pin create/list), `admin` (GC, pin delete, closure cleanup). Default `["write"]`.
- `rules`: List of `{bound_claims, bound_subject, scopes}`. A token gets the union of scopes of all matching rules. Use instead of the top-level `bound_*`/`scopes` when different subjects need different permissions:

  ```json
  "rules": [
    {"bound_subject": ["repo:myorg/*:ref:refs/heads/main"], "scopes": ["write"]},
    {"bound_subject": ["repo:myorg/infra:*"], "scopes": ["write", "admin"]}
  ]
  ```
- `ca_file`: PEM CA bundle for fetching discovery/JWKS from issuers behind a private CA (optional, see [Kubernetes](Kubernetes))
- `bearer_token_file`: token sent when fetching discovery/JWKS, for issuers that require authentication (optional). When `issuer` is empty it is taken from this token's `iss` claim.
- `jwks_url`: fetch signing keys from here and skip discovery (optional, e.g. `https://kubernetes.default.svc/openid/v1/jwks`)

## Server Configuration

```bash
niks3-server --api-token-path /path/to/token --oidc-config /path/to/oidc.json
```

OIDC works alongside the static API token, which has all scopes. `write` and `admin` imply `read`. Once any provider grants `read`, the read proxy requires authentication.

## NixOS Module

```nix
{
  services.niks3 = {
    enable = true;
    # ... other configuration ...

    oidc.providers = {
      github = {
        issuer = "https://token.actions.githubusercontent.com";
        audience = "https://niks3.example.com";
        boundClaims = {
          repository_owner = [ "myorg" ];
        };
        boundSubject = [ "repo:myorg/*:*" ];
        # scopes = [ "write" ]; or rules = [ { boundSubject = [ ... ]; scopes = [ ... ]; } ];
      };
    };
  };
}
```

## Supported Providers

| Provider | Issuer URL |
|----------|------------|
| GitHub Actions | `https://token.actions.githubusercontent.com` |
| GitLab CI | `https://gitlab.com` (or self-hosted URL) |
| Google Cloud | `https://accounts.google.com` |

## CI/CD Integration

- **[GitHub Actions](GitHub-Actions)** - Complete workflow example
- **[GitLab CI](GitLab-CI)** - Complete pipeline example
