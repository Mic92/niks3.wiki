# External Signers

niks3 signs narinfos with Nix secret key files (`--sign-key-path`). To keep the private key in an HSM or a key management service, the server can instead start a signing program and ask it to sign. The server only needs the matching public key.

Two example programs live in the repository:

| Program | Key lives in | Build |
| --- | --- | --- |
| [`niks3-openbao-signer`](https://github.com/Mic92/niks3/tree/main/cmd/niks3-openbao-signer) | OpenBao or Vault transit engine | static, ships in the niks3 image |
| [`niks3-pkcs11-signer`](https://github.com/Mic92/niks3/tree/main/cmd/niks3-pkcs11-signer) | any PKCS#11 token: HSM, YubiHSM, SoftHSM | needs cgo and the vendor's library |

Both need an **Ed25519** key. Nix only accepts Ed25519 signatures.

## How it works

The server starts the program once, without arguments, and keeps it running. Requests and responses are single JSON lines on stdin and stdout, one request at a time:

```json
{"id":1,"fingerprints":{"object-key":"base64-fingerprint"}}
{"id":1,"signatures":{"object-key":"name:base64-signature"}}
{"id":1,"error":"message"}
```

- The program signs each decoded fingerprint with plain Ed25519 and replies with the same `id`.
- `name` is the key name that Nix clients trust. It must match the name in the public key you give niks3.
- `error` fails that request. The program keeps running.
- Unknown fields are ignored in both directions. Diagnostics go to stderr.
- The server verifies every signature against the public key before using it.
- If the program exits, crashes or misbehaves, the server kills it and its process group and starts a new one on the next request. A request that hits a program which died while idle is retried once on a fresh process.

The program inherits the server's environment and runs with its permissions. Because it is started without arguments, configure it through environment variables or a wrapper script.

Any language works. The Go examples are 170 and 260 lines.

## Server options

| Flag | Environment | |
| --- | --- | --- |
| `--sign-program` | `NIKS3_SIGN_PROGRAM` | Path or name of the program |
| `--sign-public-key` | `NIKS3_SIGN_PUBLIC_KEY` | `name:base64-public-key`. Required with the program |

External signers and `--sign-key-path` keys can be combined. Each narinfo then carries one signature per signer.

## OpenBao and Vault

Create an Ed25519 key in the transit engine and give the signer a token that may only sign with it:

```console
bao secrets enable transit
bao write -f transit/keys/niks3 type=ed25519
bao policy write niks3-signer - <<'POLICY'
path "transit/sign/niks3" { capabilities = ["update"] }
POLICY
```

The public key is in `bao read transit/keys/niks3` under `keys.1.public_key`. Nix wants `name:base64`, for example `cache.example.com-1:` followed by that value.

To import an existing Nix key instead of generating a new one, use `bao transit import`. The key must be wrapped in PKCS#8.

Settings of `niks3-openbao-signer`, as flags or environment variables:

| Flag | Environment | |
| --- | --- | --- |
| `-addr` | `NIKS3_OPENBAO_ADDR` | OpenBao address |
| `-token-file` | `NIKS3_OPENBAO_TOKEN_FILE` | File with the token. It is read on every request, so a renewing agent can replace it |
| `-key` | `NIKS3_OPENBAO_KEY` | Transit key name |
| `-signature-name` | `NIKS3_OPENBAO_SIGNATURE_NAME` | Key name in signatures |

The transit mount is `transit`.

## PKCS#11 tokens

`niks3-pkcs11-signer` talks to any PKCS#11 v3.0 module that supports `CKM_EDDSA`. SoftHSM 2.7 does. Hardware support varies by vendor and firmware, so check the datasheet.

Create the key pair on the token, then print the public key for niks3:

```console
pkcs11-tool --module $MODULE --login --keypairgen --key-type EC:edwards25519 --label niks3-signing
niks3-pkcs11-signer -module $MODULE -token my-token -pin-file pin -key niks3-signing \
  -signature-name cache.example.com-1 -print-public-key
```

| Flag | Environment | |
| --- | --- | --- |
| `-module` | `NIKS3_PKCS11_MODULE` | Path to the PKCS#11 library |
| `-token` | `NIKS3_PKCS11_TOKEN` | Token label |
| `-pin-file` | `NIKS3_PKCS11_PIN_FILE` | File with the user PIN |
| `-key` | `NIKS3_PKCS11_KEY` | Label of the key pair |
| `-signature-name` | `NIKS3_PKCS11_SIGNATURE_NAME` | Key name in signatures |
| `-print-public-key` | | Print `name:base64` and exit |

The signer keeps one session open. If the token fails, the signer exits and niks3 starts a new one, which logs in again.

## NixOS

```nix
services.niks3 = {
  signProgram = pkgs.writeShellApplication {
    name = "niks3-signer";
    text = ''
      exec ${lib.getExe niks3-openbao-signer} \
        -addr https://bao.example.com:8200 -token-file /run/secrets/niks3-bao-token \
        -key niks3 -signature-name cache.example.com-1
    '';
  };
  signPublicKey = "cache.example.com-1:...";
};
```

`signProgram` takes a package, `signPublicKey` the public key. Set both. The [NixOS test](https://github.com/Mic92/niks3/blob/main/nix/checks/nixos-test-external-signer.nix) runs this against an OpenBao server.

## Kubernetes

The server starts the program as a child process, so it has to exist **inside the niks3 container**. A sidecar cannot serve it.

### OpenBao

The image ships `/bin/niks3-openbao-signer`. Keep the token in a Secret, or let an agent such as the Vault Agent injector write it to a file the signer can read:

```yaml
signing:
  existingSecret: niks3-bao        # key `token`, mounted at /secrets/signing
  program: /bin/niks3-openbao-signer
  publicKey: cache.example.com-1:...
extraEnv:
  - { name: NIKS3_OPENBAO_ADDR, value: "https://bao.example.com:8200" }
  - { name: NIKS3_OPENBAO_TOKEN_FILE, value: /secrets/signing/token }
  - { name: NIKS3_OPENBAO_KEY, value: niks3 }
  - { name: NIKS3_OPENBAO_SIGNATURE_NAME, value: cache.example.com-1 }
```

`signing.program` and `signing.publicKey` must be set together. `signing.keys` becomes optional then, and can still list key files.

### HSMs

The official image is static, so it cannot load a vendor's shared library. The PKCS#11 signer needs cgo, and network HSMs such as Luna or nShield also need their client libraries and configuration. Build your own image on top of niks3:

```dockerfile
FROM ghcr.io/mic92/niks3:latest AS niks3
FROM debian:stable-slim
COPY --from=niks3 /bin/niks3-server /bin/niks3 /bin/
COPY niks3-pkcs11-signer /bin/
COPY vendor-pkcs11.so /usr/lib/
ENTRYPOINT ["/bin/niks3-server"]
```

Then point the chart at it and pass the PIN as a Secret:

```yaml
image:
  repository: registry.example.com/niks3-hsm
signing:
  existingSecret: niks3-hsm-pin    # key `pin`
  program: /bin/niks3-pkcs11-signer
  publicKey: cache.example.com-1:...
extraEnv:
  - { name: NIKS3_PKCS11_MODULE, value: /usr/lib/vendor-pkcs11.so }
  - { name: NIKS3_PKCS11_TOKEN, value: my-token }
  - { name: NIKS3_PKCS11_PIN_FILE, value: /secrets/signing/pin }
  - { name: NIKS3_PKCS11_KEY, value: niks3-signing }
  - { name: NIKS3_PKCS11_SIGNATURE_NAME, value: cache.example.com-1 }
```

USB tokens need the device passed into the pod. Network HSMs need their client configuration inside the pod. The chart can only mount the `signing.existingSecret`, so put static configuration into your image and secrets into that Secret. Anything else needs a chart change.

## Writing your own

Implement the protocol above. Two rules matter:

1. Answer every request with the same `id`, and sign exactly the keys that were sent.
2. Sign the decoded fingerprint bytes as-is with pure Ed25519. Do not hash them first. HSM mechanisms such as `CKM_EDDSA` already do this.

The [OpenBao example](https://github.com/Mic92/niks3/blob/main/cmd/niks3-openbao-signer/main.go) is a single file with only the standard library and is a good starting point.
