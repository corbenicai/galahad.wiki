<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Tenant Isolation

**Keep each customer's memory apart from every other customer's, and see who is
using capacity at whose cost.**

| | |
|---|---|
| **Status** | Isolation works. Capacity protection is **something you configure**: see [Protecting a tenant](#protecting-a-tenant). |
| **Cross-tenant reads** | return **404** (not found), not 403 |

***

## In plain words

When two companies use the same server, neither may see the other's data.
Galahad keeps each tenant's memory under its own key. One tenant cannot ask for
another tenant's memory: the request simply finds nothing.

Galahad also **counts** what each tenant does: how often it finds something in
memory, and how often its data is pushed out to make room for another tenant.
When one customer says things got slow, you can see if another customer caused
it.

**Measuring and limiting are two separate things.** The counters are on by
default. The limits are off until you set them.

### Example

Two banks share a server. Bank A cannot read Bank B's memory. If Bank A runs a
very large job and pushes Bank B's data out, the counters show it. A reservation
set for Bank B in advance keeps the capacity Bank B is owed.

***

## The basics

**How it works**
1. Every request says which customer (tenant) it belongs to.
2. Galahad keeps each tenant's memory separate. A tenant can only find its own memory.
3. Galahad counts, per tenant, what was found, what was missed and what was pushed out.

**How to use it**
1. Choose the mode: `single` for one organisation, `multi` when customers must be kept apart.
2. Pass the customer's `tenant_id` with every request.
3. Read the counters to see who uses the memory. Set a reservation if a customer needs guaranteed room.

***

## Setting it up

Choose a tenancy mode. **There is no default**: a server that does not state its
mode refuses to start.

| Mode | Use it when |
|---|---|
| `MERLIN_TENANCY_SINGLE` | one organisation. Gives the most reuse. |
| `MERLIN_TENANCY_MULTI` | the tenants do not trust each other. Less sharing, on purpose. |

**C API**

```c
cfg.tenancy = MERLIN_TENANCY_MULTI;
merlin_init(&cfg);
```

**vLLM or SGLang**

```bash
export GALAHAD_TENANCY=multi     # or: single
```

Every call that reads or writes memory takes a `tenant_id`. Pass the ID of the
customer the request belongs to.

If the mode is not set, start-up fails with:

```text
tenancy mode not configured
```

**Choose the mode once.** A store written in one mode is refused in the other
mode (`MERLIN_ERR_TENANCY_MISMATCH`).

### Optional: a separate keyspace per tenant

```c
merlin_set_tenant_salt(tenant_id, salt);   /* salt: a 64-bit value you choose and keep */
```

This gives the tenant its own keyspace. Two tenants that send the same prompt
then share nothing.

* **It reduces reuse.** A system prompt used by 50 salted tenants is stored 50
  times instead of once. Use it where tenants are separate organisations, not
  for teams inside one company.
* **Set it after `merlin_init` and before the first request for that tenant.**
* **Never change it for a tenant that already has data.** Its saved memory would
  no longer be found. Keep the salt in your own configuration.

`merlin_get_tenant_salt(tenant_id, &salt)` tells you which salt is active
(0 = none).

***

## Seeing the pressure

```c
size_t n = 0;
merlin_get_tenant_stats(NULL, 0, &n);            /* how many tenants */

merlin_tenant_stats rows[64];
for (size_t i = 0; i < 64; i++) rows[i].struct_size = sizeof rows[i];
merlin_get_tenant_stats(rows, 64, &n);           /* n can be larger than 64: then the list was cut */
```

| Counter | Meaning |
|---|---|
| `tenant_id` | which tenant this row is about |
| `hits` / `misses` | how well this tenant's memory is working |
| `evictions_caused` | this tenant pushed saved data out |
| `evictions_suffered` | this tenant's data was pushed out |
| `blocks_materialised` | how many new entries this tenant created |

**`evictions_caused - evictions_suffered` is the pressure this tenant puts on
other tenants.** When a tenant pushes out its own data, both counters go up, so
the difference shows only the effect on others.

`merlin_reset_tenant_stats()` sets the counters back to zero, for example to
measure one time window. Saved memory is not touched.

***

## Protecting a tenant

```c
merlin_reserve_tenant_vram(tenant_id, bytes);   /* guaranteed GPU memory for this tenant */
```

* **The default reservation is zero.** Until you set one, capacity is shared
  freely.
* A multi-tenant deployment that owes a tenant guaranteed capacity should set a
  reservation for that tenant at start-up.
* If all reservations together are larger than the memory Galahad may use, the
  call returns `MERLIN_ERR_CAPACITY`.
* `bytes = 0` removes the reservation.

**In one line:** reservations protect capacity; the counters tell you who needs
one.

***

## Erasing a tenant

```c
size_t removed = 0;
merlin_forget_tenant(tenant_id, 1, &removed);
```

This removes the tenant's saved entries. With `erase_payloads = 1` it also
deletes the tenant's saved files. With `0`, the files stay on disk.

With [Encryption at Rest](Encryption-at-Rest), you can also destroy the
tenant's key in your key manager. The tenant's data can then no longer be read.

***

## Cross-tenant requests to the Inspector

The [Inspector](Inspector) applies the same rules:

| Request | Answer |
|---|---|
| tenant 1 reads its own block | **200** |
| tenant 0 asks for tenant 1's block | **404** |
| an admin reads it | 200 |
| any sub-resource (`/tensors`, `/lineage`) from another tenant | **404** |
| a mistake in a permission setting | the server refuses to start |

**Why 404 and not 403:** a 403 would confirm that the block exists. The tenant
check runs on the server and is never read from a query parameter.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `tenancy mode not configured` | `cfg.tenancy` not set, or `GALAHAD_TENANCY` not set | set `single` or `multi` |
| `MERLIN_ERR_TENANCY_MISMATCH` at start-up | the store was written in the other mode | use the original mode, or a new store directory |
| a tenant's lookups all miss | its salt changed | restore the original salt |
| one tenant slows down another | no reservation set | `merlin_reserve_tenant_vram` for the tenant you owe capacity |
| `evictions_caused` is high for one tenant | this tenant pushes others out | set reservations for the tenants you owe capacity |
| you want per-tenant memory use in bytes | there is no bytes counter per tenant | use `blocks_materialised` as an estimate |

***

## Related

* [Encryption at Rest](Encryption-at-Rest)
* [Inspector](Inspector)
* [Install](Install)
* [API Reference](API-Reference)
