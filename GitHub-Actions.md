# Using niks3 with GitHub Actions

The recommended way to push Nix build outputs from GitHub Actions is the
[`Mic92/niks3-action`](https://github.com/Mic92/niks3-action) action. It
configures the substituter, registers a `post-build-hook` so each derivation
is uploaded as soon as it finishes building, and drains the upload queue in a
post-job step. Intermediate derivations are cached even when the build later
fails or the job is cancelled. Authentication uses GitHub OIDC — no secrets.

## Server Setup

Configure your niks3 server to accept GitHub Actions OIDC tokens. See
[OIDC](OIDC) for general configuration.

```nix
{
  services.niks3.oidc.providers.github = {
    issuer = "https://token.actions.githubusercontent.com";
    audience = "https://niks3.example.com";
    boundClaims = {
      repository_owner = [ "your-org" ];
    };
  };
}
```

The action fetches the substituter URL, public keys, and OIDC audience from
the server's `/api/cache-config` endpoint, so the workflow only needs the
server URL.

## Workflow

```yaml
name: Nix Build
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  id-token: write   # Required for OIDC

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: NixOS/nix-installer-action@main
      - uses: Mic92/niks3-action@v1
        with:
          server-url: https://niks3.example.com
      - run: nix build .#foo
```

See the [action README](https://github.com/Mic92/niks3-action#readme) for the
full input reference.

Fork PRs, and jobs without `id-token: write`, still get the substituter
configured — they just don't upload.

## Restricting access with bound claims

Use these claims for access control in `boundClaims`:

| Claim | Example | Description |
|-------|---------|-------------|
| `repository` | `octo-org/octo-repo` | Full repository name |
| `repository_owner` | `octo-org` | Organization or user |
| `ref` | `refs/heads/main` | Git ref that triggered the workflow |
| `job_workflow_ref` | `octo-org/octo-repo/.github/workflows/build.yml@refs/heads/main` | Workflow file |

Example restricting to the main branch of one org:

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

## Manual setup

If you'd rather not use the action — for example to push only a specific
build output rather than every derivation — you can call `niks3 push`
directly with the OIDC token:

```yaml
      - name: Get OIDC token
        id: oidc
        run: |
          token=$(curl -s -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://niks3.example.com" | jq -r '.value')
          echo "::add-mask::$token"
          echo "token=$token" >> "$GITHUB_OUTPUT"

      - name: Push to cache
        run: |
          curl -fsSL "https://github.com/Mic92/niks3/releases/latest/download/niks3_$(uname -s)_$(uname -m).tar.gz" | tar -xzf -
          ./niks3 push \
            --server-url https://niks3.example.com \
            --auth-token "${{ steps.oidc.outputs.token }}" \
            ./result
```

## Real-World Example

- [numtide/serve-go](https://github.com/numtide/serve-go) — HTTP web server for SPA with niks3 integration
