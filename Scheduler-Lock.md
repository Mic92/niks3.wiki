# Scheduler lock

[nix-grpc-store](https://github.com/Mic92/nix-grpc-store) build farms run
one active scheduler. When several nodes may take that role, the cache's
Postgres decides who does. Each candidate opens `POST /api/farm/lead`
(scope `write`, no body) and keeps the response open. It is an NDJSON
stream with one line per heartbeat (5 s):

```
{"lead":true}
```

The first stream takes a Postgres session advisory lock and reads
`lead: true` for as long as it stays open. The others read `lead: false`
and take over within a heartbeat once the leader's stream ends. There is
no lease and no timeout. The lock goes with the connection, whichever of
scheduler, niks3 or Postgres went down. A niks3 restart costs one
re-election, which the farm rides through like a scheduler restart.

This is a private API for nix-grpc-store and may change with it.
