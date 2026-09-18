# Streaming push and build claims

## Streaming push

`niks3 push --stdin` reads store paths line by line, pushes them in
batches as they arrive (`--batch-size`, `--parallel-pushes`) and writes
one JSON line per path to stdout:

```
{"path":"/nix/store/…","status":"ok"}
{"path":"/nix/store/…","status":"error","message":"…"}
```

A line that is itself JSON is a request and is pushed as one unit, all or
nothing, with its `id` echoed in every result:

```
{"id":7,"paths":["/nix/store/…-foo","/nix/store/…-foo-dev"],"claim_token":42}
```

Closures the cache already has are skipped without walking them locally
(`POST /api/objects/present`).

## Build claims

For several builders sharing one cache. Before building, a worker opens

```
POST /api/builds/claim  {"outputs":["<hash>.narinfo",…],"inputs":[…],"token":0}
```

and reads NDJSON status lines: `built` (outputs are cached, done),
`build` with a `token` (you build, keep the stream open as heartbeat),
`wait` (someone else builds, the stream reports `built` or `failed` when
they finish), `hb` (keep-alive). A holder that disappears for three
heartbeats loses the claim to the next waiter. Re-sending the token
re-enters a held claim after a reconnect.

The holder publishes the outputs with the token (`claim_token` on the
request line above or on `POST /api/pending_closures/{id}/complete`),
which commits and releases atomically. A superseded token gets `409` /
status `stale` and publishes nothing. `POST /api/builds/fail
{"claim_token":N,"kind":"…"}` releases without a result and tells
current waiters. `GET /api/cache-config` carries `claim_heartbeat_secs`.
Parked streams are bounded by `--max-claim-streams` (503 + Retry-After
beyond).

[nix-grpc-store](https://github.com/Mic92/nix-grpc-store/blob/main/docs/farm.md)
is a build farm built on this.

