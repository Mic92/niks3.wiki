# External signers

Keep the narinfo signing key in OpenBao, Vault or an HSM. The niks3 server asks a signing program to sign, so the private key never reaches the server.

You need:

- An Ed25519 key. Nix accepts no other type.
- A signing program. This repository has two:

| Program | Key store | Where it runs |
| --- | --- | --- |
| [`niks3-openbao-signer`](https://github.com/Mic92/niks3/tree/main/cmd/niks3-openbao-signer) | OpenBao or Vault transit | Ships in the niks3 image |
| [`niks3-pkcs11-signer`](https://github.com/Mic92/niks3/tree/main/cmd/niks3-pkcs11-signer) | PKCS#11 token (HSM, SoftHSM) | You build it. It needs cgo and your vendor's library |

## Configure the server

Set both options. The server rejects one without the other.

| Flag | Environment variable | Value |
| --- | --- | --- |
| `--sign-program` | `NIKS3_SIGN_PROGRAM` | Path to the program |
| `--sign-public-key` | `NIKS3_SIGN_PUBLIC_KEY` | `name:base64-public-key` |

The server starts the program without arguments. Pass settings through environment variables or a wrapper script.

You can use `--sign-key-path` at the same time. Each narinfo then gets one signature per signer.

## Sign with OpenBao

1. Create an Ed25519 key and a policy that only allows signing with it:

   ```console
   bao secrets enable transit
   bao write -f transit/keys/niks3 type=ed25519
   bao policy write niks3-signer - <<'EOF'
   path "transit/sign/niks3" { capabilities = ["update"] }
   EOF
   ```

   To reuse an existing Nix key, import it with `bao transit import` as a PKCS#8 file.

2. Create a token with that policy and save it to a file.

3. Build the public key. Read `keys.1.public_key` from `bao read transit/keys/niks3` and prefix it with a name:

   ```text
   cache.example.com-1:<public_key>
   ```

4. Run the signer with these settings:

   | Flag | Environment variable | Value |
   | --- | --- | --- |
   | `-addr` | `NIKS3_OPENBAO_ADDR` | OpenBao address |
   | `-token-file` | `NIKS3_OPENBAO_TOKEN_FILE` | Token file. The signer rereads it on every request, so an agent can renew it |
   | `-key` | `NIKS3_OPENBAO_KEY` | Transit key name |
   | `-signature-name` | `NIKS3_OPENBAO_SIGNATURE_NAME` | Name from step 3 |

## Sign with a PKCS#11 token

The token must support `CKM_EDDSA`. SoftHSM 2.7 does. Check your hardware's datasheet.

1. Create the key pair on the token:

   ```console
   pkcs11-tool --module $MODULE --login --keypairgen \
     --key-type EC:edwards25519 --label niks3-signing
   ```

2. Print the public key:

   ```console
   niks3-pkcs11-signer -module $MODULE -token my-token -pin-file pin \
     -key niks3-signing -signature-name cache.example.com-1 -print-public-key
   ```

3. Run the signer with these settings:

   | Flag | Environment variable | Value |
   | --- | --- | --- |
   | `-module` | `NIKS3_PKCS11_MODULE` | PKCS#11 library |
   | `-token` | `NIKS3_PKCS11_TOKEN` | Token label |
   | `-pin-file` | `NIKS3_PKCS11_PIN_FILE` | File with the user PIN |
   | `-key` | `NIKS3_PKCS11_KEY` | Key pair label |
   | `-signature-name` | `NIKS3_PKCS11_SIGNATURE_NAME` | Name from step 2 |

If the token fails, the signer exits and the server starts a new one, which logs in again.

## NixOS

```nix
services.niks3 = {
  signProgram = pkgs.writeShellApplication {
    name = "niks3-signer";
    text = ''
      exec ${lib.getExe niks3-openbao-signer} \
        -addr https://bao.example.com:8200 \
        -token-file /run/secrets/niks3-bao-token \
        -key niks3 -signature-name cache.example.com-1
    '';
  };
  signPublicKey = "cache.example.com-1:...";
};
```

The [NixOS test](https://github.com/Mic92/niks3/blob/main/nix/checks/nixos-test-external-signer.nix) runs this against an OpenBao server.

## Kubernetes

The server starts the program as a child process, so the program must be inside the niks3 container. A sidecar does not work.

### OpenBao

The image includes `/bin/niks3-openbao-signer`. Store the token in a Secret, or let an agent such as the Vault Agent injector write it to a file.

```yaml
signing:
  existingSecret: niks3-bao   # key `token`, mounted at /secrets/signing
  program: /bin/niks3-openbao-signer
  publicKey: cache.example.com-1:...
extraEnv:
  - { name: NIKS3_OPENBAO_ADDR, value: "https://bao.example.com:8200" }
  - { name: NIKS3_OPENBAO_TOKEN_FILE, value: /secrets/signing/token }
  - { name: NIKS3_OPENBAO_KEY, value: niks3 }
  - { name: NIKS3_OPENBAO_SIGNATURE_NAME, value: cache.example.com-1 }
```

Set `signing.program` and `signing.publicKey` together. With a program, `signing.keys` is optional.

### HSM

The official image is static and cannot load a vendor library, so build your own. The niks3 binaries are symlinks into `/nix/store`, so copy the store as well.

1. Build an image with the signer and your vendor's PKCS#11 library:

   ```dockerfile
   FROM golang:1 AS build
   # cmd/niks3-pkcs11-signer from the niks3 repository
   COPY niks3-pkcs11-signer /src
   WORKDIR /src
   RUN go build -o /niks3-pkcs11-signer .

   FROM ghcr.io/mic92/niks3:latest AS niks3

   FROM gcr.io/distroless/cc
   COPY --from=niks3 /nix/store /nix/store
   COPY --from=niks3 /bin/niks3-server /bin/niks3 /bin/
   COPY --from=build /niks3-pkcs11-signer /bin/
   COPY vendor-pkcs11.so /usr/lib/
   ENTRYPOINT ["/bin/niks3-server"]
   ```

   `distroless/cc` provides glibc and CA certificates. If the vendor library needs more shared libraries, copy them in and set `LD_LIBRARY_PATH` in `extraEnv`.

2. Store the PIN in a Secret:

   ```console
   kubectl -n niks3 create secret generic niks3-hsm-pin --from-file=pin=./pin
   ```

3. Point the chart at the image:

   ```yaml
   image:
     repository: registry.example.com/niks3-hsm
   signing:
     existingSecret: niks3-hsm-pin   # key `pin`
     program: /bin/niks3-pkcs11-signer
     publicKey: cache.example.com-1:...
   extraEnv:
     - { name: NIKS3_PKCS11_MODULE, value: /usr/lib/vendor-pkcs11.so }
     - { name: NIKS3_PKCS11_TOKEN, value: my-token }
     - { name: NIKS3_PKCS11_PIN_FILE, value: /secrets/signing/pin }
     - { name: NIKS3_PKCS11_KEY, value: niks3-signing }
     - { name: NIKS3_PKCS11_SIGNATURE_NAME, value: cache.example.com-1 }
   ```

Limits:

- The chart mounts only `signing.existingSecret`. Put static HSM client configuration in your image.
- USB tokens need the device passed into the pod.

### SoftHSM

SoftHSM is a software token. Use it to try the setup without hardware. The image below contains the key, so do not use it in production.

1. Build the image. It creates the token and an Ed25519 key during the build:

   ```dockerfile
   FROM golang:1 AS build
   # cmd/niks3-pkcs11-signer from the niks3 repository
   COPY niks3-pkcs11-signer /src
   WORKDIR /src
   RUN go build -o /niks3-pkcs11-signer .

   FROM debian:stable-slim AS softhsm
   RUN apt-get update && apt-get install -y --no-install-recommends softhsm2 opensc
   RUN mkdir /tokens /libs \
    && echo 'directories.tokendir = /tokens' > /softhsm2.conf \
    && export SOFTHSM2_CONF=/softhsm2.conf \
    && softhsm2-util --init-token --free --label my-token --pin 1234 --so-pin 1234 \
    && pkcs11-tool --module /usr/lib/softhsm/libsofthsm2.so --login --pin 1234 \
         --keypairgen --key-type EC:edwards25519 --label niks3-signing \
    && chmod -R a+rwX /tokens \
    && cp -L /usr/lib/softhsm/libsofthsm2.so /libs/ \
    && cp -L $(ldd /libs/libsofthsm2.so | awk '/libcrypto/ {print $3}') /libs/

   FROM ghcr.io/mic92/niks3:latest AS niks3

   FROM gcr.io/distroless/cc
   COPY --from=niks3 /nix/store /nix/store
   COPY --from=niks3 /bin/niks3-server /bin/niks3 /bin/
   COPY --from=build /niks3-pkcs11-signer /bin/
   COPY --from=softhsm /libs /usr/lib/softhsm
   COPY --from=softhsm /tokens /tokens
   COPY --from=softhsm /softhsm2.conf /etc/softhsm2.conf
   ENTRYPOINT ["/bin/niks3-server"]
   ```

2. Print the public key:

   ```console
   echo 1234 > pin
   docker run --rm -v $PWD/pin:/pin -e SOFTHSM2_CONF=/etc/softhsm2.conf \
     --entrypoint /bin/niks3-pkcs11-signer niks3-softhsm \
     -module /usr/lib/softhsm/libsofthsm2.so -token my-token -pin-file /pin \
     -key niks3-signing -signature-name cache.example.com-1 -print-public-key
   ```

3. Store the PIN in a Secret:

   ```console
   kubectl -n niks3 create secret generic niks3-hsm-pin --from-file=pin=./pin
   ```

4. Install the chart with the public key from step 2:

   ```yaml
   image:
     repository: niks3-softhsm
   signing:
     existingSecret: niks3-hsm-pin
     program: /bin/niks3-pkcs11-signer
     publicKey: cache.example.com-1:...
   extraEnv:
     - { name: NIKS3_PKCS11_MODULE, value: /usr/lib/softhsm/libsofthsm2.so }
     - { name: NIKS3_PKCS11_TOKEN, value: my-token }
     - { name: NIKS3_PKCS11_PIN_FILE, value: /secrets/signing/pin }
     - { name: NIKS3_PKCS11_KEY, value: niks3-signing }
     - { name: NIKS3_PKCS11_SIGNATURE_NAME, value: cache.example.com-1 }
     - { name: SOFTHSM2_CONF, value: /etc/softhsm2.conf }
   ```

## Write your own signer

The server starts the program once and keeps it running. It sends one JSON line per request on stdin and reads one JSON line per response from stdout. Requests are sequential.

```json
{"id":1,"fingerprints":{"object-key":"base64-fingerprint"}}
{"id":1,"signatures":{"object-key":"name:base64-signature"}}
{"id":1,"error":"message"}
```

- Reply with the request's `id`. Sign every key you received.
- Base64-decode each fingerprint and sign the bytes with plain Ed25519. Do not hash them first.
- `name` must match the name in `--sign-public-key`.
- `error` fails the request. The program keeps running.
- Write diagnostics to stderr.

The server checks every signature against the public key. If the program exits or sends a bad response, the server kills it and its process group, then starts a new one on the next request. If a program that died while idle receives a request, the server retries once on a new process.

The [OpenBao signer](https://github.com/Mic92/niks3/blob/main/cmd/niks3-openbao-signer/main.go) is one file and uses only the standard library. Start from it.
