# Client Authentication

`niks3 push`, `niks3 gc`, and `niks3-hook serve` authenticate to the server
with a bearer token. The token can come from one of three sources, chosen by
flag:

| Flag | Source | Refresh |
|------|--------|---------|
| `--auth-token-path FILE` | reads a file | re-read at most once per minute |
| `--auth-token-script CMD` | runs a command | cached until 75% of `expires_at` lifetime |

If none of the flags is set, niks3 falls back to reading the file at
`$NIKS3_AUTH_TOKEN_FILE` or `$XDG_CONFIG_HOME/niks3/auth-token` — both behave
like `--auth-token-path`.

## File-backed tokens (`--auth-token-path`)

The simplest option. Put the token in a file and point niks3 at it:

```bash
niks3 push --server-url https://cache.example.com \
           --auth-token-path /run/secrets/niks3-token \
           /nix/store/...
```

The file is re-read lazily (at most once per minute), so an external process
may rotate it while a long-running `niks3-hook serve` daemon is up. This
mirrors the Kubernetes projected-service-account-token pattern: a sidecar or
systemd timer keeps the file fresh; niks3 only needs to notice eventually.

Suitable for:
- static API tokens managed by sops/vault-agent/systemd `LoadCredential`
- any environment with an external token refresher writing to a file

## Script-backed tokens (`--auth-token-script`)

For short-lived tokens that need to be minted on demand (OIDC, vault, AWS
STS), use a script. The command must print a single JSON object on stdout:

```json
{"token": "eyJhbGci...", "expires_at": "2026-05-10T14:30:00Z"}
```

`expires_at` is RFC 3339. When present, niks3 caches the token and reruns the
script after 75% of the observed lifetime has elapsed. When absent, the
script runs on every authenticated request — only do this if the script
caches internally (e.g. `aws sts`, `vault token lookup`).

Logs and progress should go to stderr; stdout must contain only the JSON.
This mirrors the AWS [`credential_process`][aws] and Kubernetes
[`ExecCredential`][k8s] conventions.

```bash
niks3 push --server-url https://cache.example.com \
           --auth-token-script "/usr/local/bin/fetch-niks3-token" \
           /nix/store/...
```

The command string is split with shell-like quoting (single/double quotes,
backslash escapes), but **no expansion or substitution** runs — `$VAR` and
`` `cmd` `` are passed literally. If you need pipes or variables, wrap the
command explicitly:

```bash
--auth-token-script "sh -c 'curl -s \"$TOKEN_URL\" | jq \"{token: .access_token}\"'"
```

### Example: GitHub Actions OIDC

GitHub Actions OIDC tokens last ~5 minutes. A token script that mints one:

```bash
#!/bin/sh
# fetch-gha-oidc-token
exec curl -sf \
  -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
  "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://cache.example.com" \
  | jq '{token: .value, expires_at: ((now + 240) | todateiso8601)}'
```

Then:

```bash
niks3-hook serve --server-url https://cache.example.com \
                 --auth-token-script /path/to/fetch-gha-oidc-token
```

The daemon refreshes the token before each batch when needed; large closures
that take longer than 5 minutes to upload no longer fail with 401.

### Example: interactive login with the OIDC device flow

People can sign in through their identity provider (Authelia, Authentik,
Keycloak, Zitadel, Dex, …) with [kubelogin], a generic OIDC client. It runs the
device flow, prints a link and code on stderr, and keeps and refreshes the
tokens in the OS keyring. This also works over SSH, with the approval in a
browser on another machine.

```nix
# niks3-oidc-token.nix
{
  lib,
  writeShellApplication,
  kubelogin-oidc,
  jq,
  issuer,
  clientId,
  # offline_access gets a refresh token, so the user approves the login once.
  extraScopes ? [ "offline_access" ],
  # "disk" on machines without a keyring.
  tokenCacheStorage ? "keyring",
}:
writeShellApplication {
  name = "niks3-oidc-token";
  runtimeInputs = [
    kubelogin-oidc
    jq
  ];
  text = ''
    kubectl-oidc_login get-token \
      --oidc-issuer-url=${lib.escapeShellArg issuer} \
      --oidc-client-id=${lib.escapeShellArg clientId} \
      ${lib.concatMapStringsSep " " (s: "--oidc-extra-scope=${lib.escapeShellArg s}") extraScopes} \
      --grant-type=device-code \
      --token-cache-storage=${lib.escapeShellArg tokenCacheStorage} |
      jq '{token: .status.token, expires_at: .status.expirationTimestamp}'
  '';
}
```

```nix
environment.systemPackages = [
  (pkgs.callPackage ./niks3-oidc-token.nix {
    issuer = "https://auth.example.com";
    clientId = "niks3-cli";
    extraScopes = [ "offline_access" "groups" ];
  })
];
```

```bash
niks3 push --server-url https://cache.example.com \
           --auth-token-script niks3-oidc-token ./result
```

The token is the ID token, so on the server set the provider's `audience`
to the client ID and restrict access with `bound_claims` (see [OIDC](OIDC)):

```json
{
  "providers": {
    "authelia": {
      "issuer": "https://auth.example.com",
      "audience": "niks3-cli",
      "bound_claims": { "groups": ["nix"] },
      "scopes": ["read", "write"]
    }
  }
}
```

Register `niks3-cli` as a public client that allows the device code and
refresh token grants. With Authelia (4.39 or later):

```yaml
identity_providers:
  oidc:
    claims_policies:
      niks3:
        id_token: [groups]
    clients:
      - client_id: niks3-cli
        client_name: niks3
        public: true
        token_endpoint_auth_method: none
        authorization_policy: one_factor
        claims_policy: niks3
        grant_types:
          - urn:ietf:params:oauth:grant-type:device_code
          - refresh_token
        scopes: [openid, profile, email, groups, offline_access]
```

Authelia leaves `groups` out of the ID token unless a claims policy adds
it, and kubelogin requests only `openid` unless more scopes are listed. A
missing `groups` claim shows up in the server log as
`required claim "groups" not found`.

[kubelogin]: https://github.com/int128/kubelogin

### Example: HashiCorp Vault

```bash
--auth-token-script "vault read -format=json secret/niks3-token"
```

(adapt the JSON shape with a small wrapper if needed.)

## mTLS client certificates

When the server sits behind a reverse proxy that verifies client
certificates, the cert is the credential — no bearer token required.
See [mTLS](mTLS).

## Server side

The server takes the token from the `Authorization: Bearer` header, or from the
password of HTTP Basic auth, which is how Nix sends netrc credentials. It checks
the token against its API token
(`--api-token-path`), its OIDC providers (`--oidc-config`), or accepts
verified mTLS client certs via `--mtls-proxy-header`. See [OIDC](OIDC)
and [mTLS](mTLS).

[aws]: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sourcing-external.html
[k8s]: https://kubernetes.io/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins
