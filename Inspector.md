<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Memory Inspector

**A read-only window into what the engine remembered, and when.**

| | |
|---|---|
| **Status** | Works. A separate program, never linked into your server |
| **Safety** | the inspector **cannot write** to the directory it reads |
| **Runs** | `merlin-inspector --data-dir /var/galahad --listen 127.0.0.1:8080 --token-file tokens.txt` |

The tool is named `merlin-inspector`.

***

## In plain words

The engine's memory is invisible. You cannot see what it kept, what it threw
away, or what it was holding when something went wrong.

This is a small separate program that reads the stored records and shows them:
a timeline of what happened, what each stored block contains, and how one step
led to another.

**It only reads.** It can run while your server is down, which is exactly when
you most need to know what happened.

### The everyday example

An agent gave a strange answer at 2 a.m. In the morning you open the inspector,
find that moment on the timeline, and see which stored memory the model was
using when it answered.

***

## Running it

```bash
merlin-inspector --data-dir /var/galahad --listen 127.0.0.1:8080 --token-file tokens.txt
```

| Option | Meaning |
|---|---|
| `--data-dir DIR` | the Galahad data directory to read |
| `--listen HOST:PORT` | where to listen (default `127.0.0.1:8080`) |
| `--token-file PATH` | who may connect, and what they may do (see below) |
| `--audit-log PATH` | write a security log of every request |
| `--no-auth` | for development only; works on localhost only and warns on every request |
| `--help` | list every option |

Without `--token-file` (and without `--no-auth`), every route that needs a
login returns **503**.

**It is a separate program and is never linked into your server.** A library
that opens a network port inside someone else's process is a surprise and a
security question you did not ask for.

**Bind it to localhost, or put it behind your own authentication.** It shows
stored content.

### The token file

One line per identity: `<token> <tenant> <permissions>`. Permissions are
`inspect`, `rewind`, or both, separated by a comma. Lines starting with `#` are
comments.

```text
# token         tenant   permissions
s3cret-token-a  acme     inspect
s3cret-token-b  acme     inspect,rewind
```

Clients send the token as a bearer token. A tenant of `*` sees every tenant;
the inspector warns about that at startup.

***

## It cannot change what it inspects

The whole data directory is hashed before and after a full run, and the hashes
match. The data is opened read-only. A damaged end of a record file is
reported, never cut off.

That is what makes it safe to point at production data.

***

## Multi tenant safety

If you run multiple tenants, the inspector enforces the same isolation:

| | |
|---|---|
| a tenant reads its own block | **200** |
| **another tenant asks for it** | **404, not 403** |
| every sub resource (`/tensors`, `/lineage`) | **404** across tenants |
| a misspelled permission in the token file | **exit 2**: it refuses to start |

**404 instead of 403 is on purpose:** a 403 would confirm that the block
exists, and that is already an answer the caller may not be allowed to get.

See [Tenant Isolation](Tenant-Isolation).

***

## Rewind

Rewind happens in **your server**, through the C API:

```c
merlin_set_rewind_permission(1);   /* default is DENIED */
merlin_rewind(...);
```

**Permission defaults to denied.** A host that never calls
`merlin_set_rewind_permission(1)` cannot rewind.

**`merlin_rewind` does not do the restore itself.** It checks permission, the
context, pins and the record, then gives you a description of what to restore.
**Your host does the restore.** The engine will not reach into your inference
context behind your back.

**Permission is checked first, before existence**, so the status code cannot be
used to find out whether a block exists.

**Every successful rewind writes an audit entry** and returns its id.

**Rewind restores memory, not the world.** The email was still sent, the card
was still charged. Undoing side effects is out of scope.

**The inspector's own rewind endpoint does not call `merlin_rewind`.** The
inspector is a separate program with no inference context. It shows you what a
rewind would target; your server performs it. Only a token with the `rewind`
permission can use that endpoint.

***

## What it does not do

| | |
|---|---|
| No plain language "what the model was thinking" | it shows what was stored, not an interpretation |
| No token level attribution inside a block | inventing either would be a guess shown as a fact |
| No writes, ever | by design |

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| refuses to start, exit 2 | a permission name in the token file is misspelled, or a bad option | fix the token file; it will not silently drop a permission you think you granted |
| every request returns 503 | no `--token-file` given | start it with `--token-file` |
| `--no-auth` refuses to start | it is bound to an address other than localhost | use `--listen 127.0.0.1:PORT`, or use a token file |
| cross tenant request returns 404 | working as designed | that is isolation, not a missing block |
| `merlin_rewind` returns denied | permission defaults to off | call `merlin_set_rewind_permission(1)` in your server |
| `merlin_rewind` returns busy | that block is in use right now | retry after the running work finishes |
| rewind "worked" but the agent repeats itself | you restored memory but not your own history | restore both, or neither |

***

## Related

* [Replay](Replay): reproducing a whole run, not one moment
* [Tenant Isolation](Tenant-Isolation) · [Install](Install)
