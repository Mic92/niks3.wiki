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

### Example: HashiCorp Vault

```bash
--auth-token-script "vault read -format=json secret/niks3-token"
```

(adapt the JSON shape with a small wrapper if needed.)

## mTLS client certificates

If the niks3 server sits behind a reverse proxy that verifies client
certificates, the certificate is the credential and no bearer token is
required. Pass the cert and skip the auth flags entirely:

```sh
niks3 push --server-url https://niks3.example.com \
  --client-cert /etc/niks3/client.pem \
  --client-key  /etc/niks3/client.key \
  --ca-cert     /etc/niks3/ca.pem \
  ./result
```

Server side, the proxy must set a header to `SUCCESS` after verifying the
cert and the server must be told to trust it via `--mtls-proxy-header`.
With the NixOS module:

```nix
services.niks3.nginx = {
  enable = true;
  domain = "niks3.example.com";
  mtls = {
    enable = true;
    clientCAFile = "/etc/niks3/client-ca.pem";
    # require = true;  # `optional` (default) lets bearer-token auth coexist
  };
};
```

This configures nginx with `ssl_verify_client` and sets
`X-SSL-Client-Verify` on proxied requests. niks3 trusts that header only
because `--mtls-proxy-header` opts in. **Never enable it without a proxy in
front that overrides the header on every request** — otherwise any client can
fake `X-SSL-Client-Verify: SUCCESS`.

## Server side

The server validates incoming bearer tokens against its API token
(`--api-token-path`), its OIDC providers (`--oidc-config`), or accepts a
verified mTLS client cert via `--mtls-proxy-header` (above). See
[OIDC](OIDC) for OIDC provider configuration.

[aws]: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sourcing-external.html
[k8s]: https://kubernetes.io/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins
