# Using niks3 with GitHub Actions

This guide shows how to push Nix build outputs to niks3 from GitHub Actions using OIDC authentication.

## Server Configuration

Configure your niks3 server to accept GitHub Actions OIDC tokens:

```nix
{
  services.niks3 = {
    enable = true;
    # ... other configuration ...

    oidc.providers = {
      github = {
        issuer = "https://token.actions.githubusercontent.com";
        audience = "https://niks3.example.com";  # Your niks3 server URL
        boundClaims = {
          repository_owner = [ "your-org" ];  # Restrict to your GitHub org
        };
        # Optional: restrict to specific repos
        # boundSubject = [ "repo:your-org/*:*" ];
      };
    };
  };
}
```

## GitHub Actions Workflow

```yaml
name: Nix Build

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write  # Required for OIDC token

    steps:
      - uses: actions/checkout@v4

      - uses: cachix/install-nix-action@v31
        with:
          extra_nix_config: |
            extra-substituters = https://cache.example.com
            extra-trusted-public-keys = my-cache-1:base64encodedpublickey...

      - name: Get OIDC token
        id: oidc
        run: |
          token=$(curl -s -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://niks3.example.com" | jq -r '.value')
          echo "::add-mask::$token"
          echo "token=$token" >> "$GITHUB_OUTPUT"

      - name: Build
        run: nix build --log-format bar-with-logs

      - name: Push to cache
        run: |
          curl -fsSL "https://github.com/Mic92/niks3/releases/latest/download/niks3_$(uname -s)_$(uname -m).tar.gz" | tar -xzf -
          ./niks3 push \
            --server-url https://niks3.example.com \
            --auth-token "${{ steps.oidc.outputs.token }}" \
            ./result
```

## Key Points

### Permissions

The workflow requires `id-token: write` permission to request OIDC tokens from GitHub.

### OIDC Token Request

The token is requested with an `audience` parameter that must match the `audience` configured on the niks3 server:

```bash
curl -s -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
  "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://niks3.example.com"
```

### Downloading niks3

The binary is downloaded directly from GitHub releases:

```bash
curl -fsSL "https://github.com/Mic92/niks3/releases/latest/download/niks3_$(uname -s)_$(uname -m).tar.gz" | tar -xzf -
```

This automatically selects the correct binary for the runner's OS and architecture.

### Security

- The OIDC token is masked in logs using `::add-mask::`
- The server validates the token's issuer, audience, and claims
- Use `boundClaims` to restrict which repositories can push to your cache

## Claim-Based Access Control

GitHub Actions OIDC tokens include claims you can use for access control:

| Claim | Example | Description |
|-------|---------|-------------|
| `repository` | `octo-org/octo-repo` | Full repository name |
| `repository_owner` | `octo-org` | Organization or user |
| `ref` | `refs/heads/main` | Git ref that triggered the workflow |
| `job_workflow_ref` | `octo-org/octo-repo/.github/workflows/build.yml@refs/heads/main` | Workflow file reference |

Example restricting to main branch only:

```nix
{
  services.niks3.oidc.providers.github = {
    issuer = "https://token.actions.githubusercontent.com";
    audience = "https://niks3.example.com";
    boundClaims = {
      repository_owner = [ "your-org" ];
      ref = [ "refs/heads/main" ];
    };
  };
}
```

## Alternative: Using Nix to Get niks3

Instead of downloading the binary, you can build niks3 via Nix:

```yaml
      - name: Push to cache
        run: |
          nix build -o niks3 github:Mic92/niks3
          niks3/bin/niks3 push \
            --server-url https://niks3.example.com \
            --auth-token "${{ steps.oidc.outputs.token }}" \
            ./result ./niks3
```

This approach also pushes niks3 itself to the cache, which can be useful to speed up future runs.
