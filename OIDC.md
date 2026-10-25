# OIDC Authentication

CI systems such as GitHub Actions, GitLab CI or Kubernetes can authenticate to niks3 with short-lived OIDC tokens instead of a static secret. The server verifies the token's signature against the issuer, checks its claims against your configuration, and grants a set of scopes.

```bash
niks3-server --api-token-path /path/to/token --oidc-config /path/to/oidc.json
```

The static API token keeps working and always has all scopes.

People can use OIDC too, by signing in to an identity provider such as Authelia or Keycloak with the device flow. See [interactive login](Authentication#example-interactive-login-with-the-oidc-device-flow).

## Scopes

| Scope   | Allows                                          |
|---------|-------------------------------------------------|
| `read`  | Fetching through the read proxy                 |
| `write` | Uploading, creating/moving pins, listing pins   |
| `admin` | Garbage collection, deleting pins, closure cleanup |

`write` and `admin` imply `read`. The read proxy is public until some provider grants `read`; from then on it requires authentication. Nix presents the token as the password of HTTP Basic auth, see [Gated reads](Private-S3-Buckets#gated-reads).

## Minimal configuration

One provider, one set of conditions, default scope `write`:

```json
{
  "providers": {
    "github": {
      "issuer": "https://token.actions.githubusercontent.com",
      "audience": "https://niks3.example.com",
      "bound_claims": { "repository_owner": ["myorg"] },
      "bound_subject": ["repo:myorg/*:*"]
    }
  }
}
```

A token is accepted when its `aud` equals `audience`, every claim in `bound_claims` matches one of the listed values, and `sub` matches one of `bound_subject`. All patterns support `*` and `?` globs.

## Rules: different permissions per subject

When subjects of the same issuer need different permissions, replace the top-level `bound_claims`/`bound_subject`/`scopes`/`pins` with a list of `rules`. A token receives the union of all rules it matches.

```json
{
  "providers": {
    "github": {
      "issuer": "https://token.actions.githubusercontent.com",
      "audience": "https://niks3.example.com",
      "rules": [
        { "bound_subject": ["repo:myorg/*:ref:refs/heads/main"], "scopes": ["write"] },
        { "bound_subject": ["repo:myorg/infra:ref:refs/heads/main"], "scopes": ["write"], "pins": ["worker-*"] },
        { "bound_subject": ["repo:myorg/infra:*"], "scopes": ["write", "admin"] }
      ]
    }
  }
}
```

Here every repository's main branch may push, only `myorg/infra` main may repoint `worker-*` pins, and any `myorg/infra` ref may run GC.

## Reserved pins

Normally any `write` token can create or repoint any pin. `pins` on a rule (or provider) lists glob patterns of pin names that are reserved: only tokens matching that rule, or an admin (static token, mTLS, `admin` scope), may write them. Everyone else gets `403`. Pins matching no pattern are unaffected. A rule with `pins` must grant `write` or `admin`. See [Pinning](Pinning).

## Field reference

| Field | Required | Description |
|-------|----------|-------------|
| `issuer` | yes¹ | Issuer URL; used for discovery and matched against `iss` |
| `audience` | yes | Expected `aud` claim, usually the niks3 URL |
| `bound_claims` | no | Map of claim → allowed glob patterns |
| `bound_subject` | no | Allowed glob patterns for `sub` |
| `scopes` | no | Scopes granted on match, default `["write"]` |
| `pins` | no | Pin name patterns reserved for this provider |
| `rules` | no | List of `{bound_claims, bound_subject, scopes, pins}`; excludes the four fields above |
| `jwks_url` | no | Fetch signing keys here and skip discovery |
| `ca_file` | no | PEM CA bundle for discovery/JWKS behind a private CA (see [Kubernetes](Kubernetes)) |
| `bearer_token_file` | no | Token sent when fetching discovery/JWKS |

¹ May be omitted when `bearer_token_file` is set; the issuer is then read from that token's `iss` claim.

## NixOS module

```nix
services.niks3.oidc.providers.github = {
  issuer = "https://token.actions.githubusercontent.com";
  audience = "https://niks3.example.com";
  boundClaims.repository_owner = [ "myorg" ];
  boundSubject = [ "repo:myorg/*:*" ];
  # scopes = [ "write" ];
  # pins = [ "release-*" ];
  # or instead: rules = [ { boundSubject = [ ... ]; scopes = [ ... ]; pins = [ ... ]; } ];
};
```

## Issuers

| Provider | Issuer URL | Guide |
|----------|------------|-------|
| GitHub Actions | `https://token.actions.githubusercontent.com` | [GitHub Actions](GitHub-Actions) |
| GitLab CI | `https://gitlab.com` or your instance URL | [GitLab CI](GitLab-CI) |
| Kubernetes | cluster issuer | [Kubernetes](Kubernetes) |
| Google Cloud | `https://accounts.google.com` | |
