# Streaming push

`niks3 push --stdin` reads store paths line by line, pushes them in
batches as they arrive (`--batch-size`, `--parallel-pushes`) and writes
one JSON line per path to stdout:

```
{"path":"/nix/store/…","status":"ok"}
{"path":"/nix/store/…","status":"error","message":"…"}
```

When the server has signing keys, an `ok` line also carries the signatures
it made for the path, so a producer can add them to its own store:

```
{"path":"/nix/store/…","status":"ok","signatures":["cache-1:…"]}
```

The field is left out for paths the cache already had and when the server
does not sign.

A path whose NAR is larger than the server's limit (`--max-nar-size`) is
left out of the cache. Its line is still `ok` and says why:

```
{"path":"/nix/store/…","status":"ok","message":"…","skipped":"max-nar-size"}
```

Two producers can build the same derivation and get different results.
The cache serves the build that was signed first. The push of the other
build gets an `ok` line that names the NAR hash the cache serves:

```
{"path":"/nix/store/…","status":"ok","other_build":"sha256:…"}
```

The pushed build is then missing from the cache, and the line has no
`signatures`. A path the cache already had when the push started gets a
plain `ok` line, whichever build it holds.

A line that is itself JSON is a request and is pushed as one unit, all or
nothing, with its `id` echoed in every result:

```
{"id":7,"paths":["/nix/store/…-foo","/nix/store/…-foo-dev"]}
```

A line can also name a derivation as `/nix/store/…-foo.drv^*` to push its outputs
and [realisations](Content-Addressed-Derivations) (since niks3 1.20.0).

A `message` longer than 4 KiB is cut off.

Closures the cache already has are skipped without walking them locally
(`POST /api/closures/exists`).
