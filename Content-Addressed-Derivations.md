# Content-addressed derivations

> **Available since:** niks3 1.20.0, on both the server and the client.

The output path of a floating
[content-addressed (CA) derivation](https://nix.dev/manual/nix/latest/store/derivation/outputs/content-address.html)
is only known after the build. To substitute it, Nix needs a *realisation* that
says which store path a derivation output became. niks3 uploads the realisations
together with the outputs, and the server signs them with the same keys as the
narinfos.

## Pushing

Pushing an output path also pushes the realisation of the derivation that built it:

```bash
niks3 push /nix/store/...-foo
```

### Outputs that are already cached

A changed CA derivation can produce the same output as before. The output is then
cached already, but the realisation of the new derivation is not, and without it
Nix would build that derivation again. Name the derivation to push it:

```bash
niks3 push '/nix/store/...-foo.drv^*'     # all outputs
niks3 push '/nix/store/...-foo.drv^out'   # one output
```

This also works with [`niks3 push --stdin`](Streaming-Push). Use the resolved
derivation, which is what Nix passes to a post-build hook in `$DRV_PATH`. For other
kinds of derivations this form simply pushes the outputs.

### Post-build hook

The [auto-upload hook](Auto-Upload) names the built derivation by itself.

## Substituting

Clients need the `ca-derivations` experimental feature and the public key of the
cache in `trusted-public-keys`, as for any other path.

## Nix versions

Nix 2.35 changed where realisations are stored in a binary cache. niks3 supports
both layouts and uploads the one of the Nix version that runs on the pushing
machine:

| Nix version | Key in the cache |
|---|---|
| 2.35 and newer | `build-trace-v2/<drv>/<output>.doi` |
| older | `realisations/<hash>!<output>.doi` |

A client only finds realisations in the layout of its own Nix version, so push with
a version from the same side of 2.35 as the clients that substitute.

## Upgrading

Upgrade the server first. A 1.20.0 client uploads only the old layout to an older
server, and an older server does not sign realisations.

Paths pushed with an older niks3 have no realisations in the cache. Push them once
more as `<drv>^*` to add them.
