#  Lesson: Caching

## Overview

We have discussed [data partitioning](2025-08-04-partitioning.md) and [data replication](2025-04-22-data-replication.md)
as means of improving system availability and reducing latency. In this lesson we discuss yet another technique for improving the latency of a system i.e. caching.
Caching is a form of data replication that offers best-effort guarantees [2].

Specifically, in this lesson we briefly discuss the following approaches to caching:

- Cache-aside caching
- Read-through caching
- Write-through caching
- Write-behind caching
- Client-side caching
- Distributed caching



## Caching methods

Let's first see what caching is. Caching is a technique whereby we keep a temporary copy
of the data closer to where the data is accessed. (We can also cache the _absence_ of data; see [Lesson 19: Negative Caching](2026-04-28-Negative-Caching.md).)
Thus, apart from the main storage, we maintain one or more copies of the data in one or more locations [1]. In web applications,
we typically don't cache the whole dataset but rather a small, frequently accessed portion of it. Caching unavoidably brings up the
issue of data consistency, i.e. how up to date the cached data is. We discuss one way to deal with this, time-to-live, in [Lesson 18: Cache Replacement](2026-01-26-Cache-Replacement.md).

---
> **Caching is difficult**
> The main challenge with caching is cache invalidation, i.e. making sure cached data is updated when the underlying data changes. Phil Karlton famously called it one of the two hard things in computer science [3].
> For example, Meta's engineering team spent years improving the cache consistency of their TAO system from six nines to ten nines, i.e. from 99.9999% to 99.99999999% [3].
> The difficulty arises from the nature of modern systems: the cache is mutated both when it is filled on reads and when invalidations are processed on writes.
> When a cache fill and an invalidation for the same key are in flight at the same time, they can arrive out of order and leave stale data in the cache indefinitely [3].

---


Now that we understand what caching is, let's look at some approaches to it.
For more information on these see [1].


Each approach below comes with a short Python program, which you can run. The programs don't use real servers: the database and the cache are dictionaries, and each call adds what it would cost to a simulated clock, 10 ms for a database query and 1 ms for a call to a cache server across the network. That way they run in a fraction of a second, give the same numbers every time, and show where the time goes.

### Cache-aside caching

This is probably the most commonly used caching strategy [1]. In this approach we maintain a cache,
either as a separate server, e.g. Redis, or inside the application. When the item we are looking
for is in the cache, i.e. a cache hit, access latency is very small. When the item is not found, the cache
reports a miss and the application queries the database. The application is also responsible for populating
the cache with the result.


In code, the cache is a plain key-value store, and the two functions of the application do all the work:

```python
import random


class Clock:
    """simulated time in milliseconds, so the run is quick and always gives the same numbers"""
    ms = 0.0


class Database:
    """the source of truth: 10 ms a query"""
    def __init__(self, rows):
        self.rows, self.queries = dict(rows), 0

    def get(self, key):
        Clock.ms += 10; self.queries += 1
        return self.rows.get(key)

    def put(self, key, value):
        Clock.ms += 10; self.queries += 1
        self.rows[key] = value


class Cache:
    """a passive key-value store, like Redis: 1 ms a call, and it never talks to the database"""
    def __init__(self):
        self.items = {}

    def get(self, key):
        Clock.ms += 1
        return self.items.get(key)

    def set(self, key, value):
        Clock.ms += 1
        self.items[key] = value

    def delete(self, key):
        Clock.ms += 1
        self.items.pop(key, None)


db = Database({f"user:{i}": f"profile {i}" for i in range(1000)})
cache = Cache()


# cache-aside: the application does all the work
def get_user(key):
    value = cache.get(key)
    if value is None:            # a miss: the application reads the database...
        value = db.get(key)
        cache.set(key, value)    # ...and puts the result in the cache itself
    return value


def update_user(key, value):
    db.put(key, value)           # the database first, then drop the cached copy
    cache.delete(key)


# a skewed workload, as most are: 80% of the requests are for 20 popular users
random.seed(1)
requests = [f"user:{random.randrange(20) if random.random() < 0.8 else random.randrange(1000)}"
            for _ in range(10_000)]
for key in requests:
    get_user(key)
print(f"{len(requests)} reads, {db.queries} database queries: hit ratio {1 - db.queries / len(requests):.1%}")
print(f"mean read latency {Clock.ms / len(requests):.2f} ms, against 10 ms without the cache")

# the race of the note above: a read and a write of the same key interleave
cache.delete("user:7")
old = db.get("user:7")                          # reader: a miss, so it reads the database...
update_user("user:7", "profile 7, new email")   # writer: updates the database, deletes the cached copy
cache.set("user:7", old)                        # reader: ...and caches what it read, now stale
print(f"cache: {get_user('user:7')!r}, database: {db.rows['user:7']!r}")
```

Its output:

```
10000 reads, 853 database queries: hit ratio 91.5%
mean read latency 1.94 ms, against 10 ms without the cache
cache: 'profile 7', database: 'profile 7, new email'
```

With 80% of the requests going to 20 users, most reads are hits: the mean read takes about 2 ms instead of 10. On a write, `update_user` deletes the cached copy rather than updating it, and the next read loads the new value. Deleting is the usual choice: two writers that each update the cache can finish in either order, but two deletes can't conflict.

The last four lines play out the race of the note above, one step at a time. The reader misses and reads the database. Before it fills the cache, the writer updates the database and deletes the key. Then the reader fills the cache with what it read, which is now out of date, and it stays there until something deletes it. A time-to-live bounds how long that lasts; leases, as in Memcache at Facebook, prevent it [4].

### Read-through caching

This is similar to cache-aside. The difference is that in read-through caching the cache itself is responsible for querying
the database on a miss and updating itself. The cache is therefore not a passive component.


Here the cache is given a function that loads a key, and the application only ever calls `cache.get`. A real cache also has a limited size, so this one keeps at most `capacity` items and evicts the least recently used one when it is full (see [Lesson 18: Cache Replacement](2026-01-26-Cache-Replacement.md)). The program runs the workload of the previous example against caches of several sizes:

```python
import random
from collections import OrderedDict


class Clock:
    """simulated time in milliseconds"""
    ms = 0.0


class Database:
    """the source of truth: 10 ms a query"""
    def __init__(self, rows):
        self.rows, self.queries = dict(rows), 0

    def get(self, key):
        Clock.ms += 10; self.queries += 1
        return self.rows.get(key)


class ReadThroughCache:
    """the cache loads what it misses itself; it holds at most `capacity` items and evicts the least recently used"""
    def __init__(self, load, capacity):
        self.load, self.capacity = load, capacity
        self.items = OrderedDict()

    def get(self, key):
        Clock.ms += 1
        if key in self.items:
            self.items.move_to_end(key)          # most recently used now
            return self.items[key]
        value = self.items[key] = self.load(key)
        if len(self.items) > self.capacity:
            self.items.popitem(last=False)       # evict the least recently used
        return value


random.seed(1)
requests = [f"user:{random.randrange(20) if random.random() < 0.8 else random.randrange(1000)}"
            for _ in range(10_000)]
for capacity in (10, 20, 50, 200, 1000):
    Clock.ms = 0.0
    db = Database({f"user:{i}": f"profile {i}" for i in range(1000)})
    cache = ReadThroughCache(db.get, capacity)
    for key in requests:
        cache.get(key)                           # the application only ever talks to the cache
    print(f"capacity {capacity:4d}: hit ratio {1 - db.queries / len(requests):5.1%}, "
          f"mean read latency {Clock.ms / len(requests):5.2f} ms")
```

Its output:

```
capacity   10: hit ratio 31.1%, mean read latency  7.89 ms
capacity   20: hit ratio 56.6%, mean read latency  5.34 ms
capacity   50: hit ratio 80.9%, mean read latency  2.91 ms
capacity  200: hit ratio 83.9%, mean read latency  2.62 ms
capacity 1000: hit ratio 91.5%, mean read latency  1.85 ms
```

A cache that holds the 20 popular users, plus some room for the others, gets most of the benefit: going from 50 items to 200 barely helps, and holding all 1,000 users only takes the hit ratio to the 91.5% of the cache-aside example, which had no size limit. That is why caching a small part of the data is usually enough.

### Write-through and write-behind caching

The two approaches above are strategies for caching reads [1]. Often we also want the cache to handle writes.
With cache-aside, the application is responsible for writes, as the cache is a passive component.
With read-through caching, however, we have two options [1]:

- Write-through caching
- Write-behind caching

In write-through caching, an update to the cache is propagated immediately, i.e. synchronously, to the backing store [1].
The write completes only once the backing store has acknowledged it, so the write latency is dominated by the latency of the backing store, which can be significant [1].


A write-through cache is a read-through cache with a `put` that writes to the database before it returns:

```python
from collections import OrderedDict


class Clock:
    """simulated time in milliseconds"""
    ms = 0.0


class Database:
    """the source of truth: 10 ms a query"""
    def __init__(self, rows):
        self.rows, self.reads, self.writes = dict(rows), 0, 0

    def get(self, key):
        Clock.ms += 10; self.reads += 1
        return self.rows.get(key)

    def put(self, key, value):
        Clock.ms += 10; self.writes += 1
        self.rows[key] = value


class WriteThroughCache:
    """a read-through cache that also takes the writes, and passes each to the database before it returns"""
    def __init__(self, db):
        self.db, self.items = db, {}

    def get(self, key):
        Clock.ms += 1
        if key not in self.items:
            self.items[key] = self.db.get(key)
        return self.items[key]

    def put(self, key, value):
        Clock.ms += 1
        self.db.put(key, value)      # synchronously: the write is done when the database has it
        self.items[key] = value      # the cache gets the new value, rather than losing the old one


db = Database({f"user:{i}": f"profile {i}" for i in range(10)})
cache = WriteThroughCache(db)

start = Clock.ms
cache.put("user:3", "profile 3, new email")
print(f"a write takes {Clock.ms - start:.0f} ms: the cache's 1 ms and the database's 10 ms")

start = Clock.ms
print(f"read after write: {cache.get('user:3')!r} in {Clock.ms - start:.0f} ms, a hit")
print(f"cache and database agree: {cache.items['user:3'] == db.rows['user:3']}")
```

Its output:

```
a write takes 11 ms: the cache's 1 ms and the database's 10 ms
read after write: 'profile 3, new email' in 1 ms, a hit
cache and database agree: True
```

The write costs the database's 10 ms plus the cache's 1 ms, but afterwards the cache holds the new value, so the next read is a hit. With cache-aside, the write deletes the cached copy and the next read misses.

In write-behind (or write-back) caching, the write completes as soon as the cache is updated, and the update is propagated to the backing store asynchronously.
The cache may therefore accept multiple updates before writing them to the database [1]. Writes are fast, but updates can be lost if the cache fails before flushing them.


A write-behind cache keeps the keys it has changed but not yet written, its dirty keys, and writes them to the database in batches. If a key changes several times between two flushes, only its last value is written. Page-view counters, which change all the time and where losing a few counts is acceptable, are a typical use:

```python
import random


class Clock:
    """simulated time in milliseconds"""
    ms = 0.0


class Database:
    """the source of truth: 10 ms a query. Only the flushes write to it, in the background,
    so its time is its own and not the writers'"""
    def __init__(self):
        self.rows, self.writes, self.busy_ms = {}, 0, 0.0

    def put(self, key, value):
        self.busy_ms += 10; self.writes += 1
        self.rows[key] = value


class WriteBehindCache:
    """takes writes into memory and passes them to the database later, in batches"""
    def __init__(self, db, flush_every):
        self.db, self.flush_every = db, flush_every
        self.items, self.dirty, self.since_flush = {}, set(), 0

    def put(self, key, value):
        Clock.ms += 1
        self.items[key] = value
        self.dirty.add(key)              # to be written: only the last value of each key is
        self.since_flush += 1
        # a real cache flushes from a background thread, every few seconds; flushing every
        # `flush_every` writes does the same here, and keeps the run repeatable
        if self.since_flush == self.flush_every:
            self.flush()

    def flush(self):
        for key in sorted(self.dirty):
            self.db.put(key, self.items[key])
        self.dirty.clear()
        self.since_flush = 0

    def crash(self):
        """the cache process dies: what it held only in memory is gone"""
        lost = len(self.dirty)
        self.items, self.dirty = {}, set()
        return lost


# page-view counters: 10,000 increments of 50 pages, the kind of write load write-behind suits
random.seed(2)
pages = [f"page:{random.randrange(50)}" for _ in range(10_000)]

db = Database()
cache = WriteBehindCache(db, flush_every=1000)
views = {}
for page in pages:
    views[page] = views.get(page, 0) + 1
    cache.put(page, views[page])
print(f"{len(pages)} writes, {Clock.ms / len(pages):.0f} ms each")
print(f"{db.writes} database writes, {db.busy_ms / 1000:.0f} s of database time: "
      f"{len(pages) / db.writes:.0f} updates to a database write")
print(f"write-through: {len(pages)} database writes, {len(pages) * 10 / 1000:.0f} s, and 11 ms a write")

# 500 more views, then the cache crashes before its next flush
for page in pages[:500]:
    views[page] += 1
    cache.put(page, views[page])
lost = cache.crash()
missing = sum(views[p] - db.rows[p] for p in views)
print(f"crash: {lost} keys had not been flushed, and the database is {missing} views short")
```

Its output:

```
10000 writes, 1 ms each
500 database writes, 5 s of database time: 20 updates to a database write
write-through: 10000 database writes, 100 s, and 11 ms a write
crash: 50 keys had not been flushed, and the database is 500 views short
```

Each write takes 1 ms, the cache's time only, and the database does 500 writes instead of 10,000, because each flush writes each of the 50 counters once, however many times it changed. The price shows in the last line: when the cache crashes, everything since the last flush is lost. A real write-behind cache also has to flush from a background thread, retry the writes that fail, and keep flushes in order, which is why it is usually a feature of a cache product rather than something an application builds.

### Client-side caching

Cache servers like Redis keep data in memory. However, the application must still talk to the server
over the network using the Redis protocol. Depending on the application, this may not be good enough,
as this last-mile latency can still be significant [1].

Client-side caching places the cache layer inside the application itself [1].
It typically combines read-through and write-behind caching, so that both reads and writes are fast [1].
Note, however, that client-side caching makes transactions hard to guarantee, because of the additional indirection and latency between the application and the database [1].


With several instances of the application, each has its own copy, and a write by one instance leaves the others' copies stale. Redis solves this with client tracking: the server remembers which clients read which keys and sends them an invalidation message when a key changes. The program below has two instances, `a` and `b`, in front of one cache server, with tracking off and then on. To keep it short, writes go straight to the server rather than through a write-behind buffer as in the previous example:

```python
import random
from collections import defaultdict


class Clock:
    """simulated time in milliseconds"""
    ms = 0.0


class CacheServer:
    """a Redis-like server across the network: 1 ms a round trip. With tracking on, it remembers
    which clients hold which keys and tells them when one changes, as Redis's client tracking does"""
    def __init__(self, rows, tracking):
        self.items, self.tracking = dict(rows), tracking
        self.holders = defaultdict(set)

    def get(self, client, key):
        Clock.ms += 1
        if self.tracking:
            self.holders[key].add(client)
        return self.items[key]

    def put(self, client, key, value):
        Clock.ms += 1
        self.items[key] = value
        for other in self.holders.pop(key, set()) - {client}:
            other.invalidate(key)        # pushed on the connection the client already has open


class Client:
    """the cache inside the application: a dictionary, so a hit costs a microsecond and no network"""
    def __init__(self, server):
        self.server, self.local = server, {}

    def get(self, key):
        Clock.ms += 0.001
        if key not in self.local:
            self.local[key] = self.server.get(self, key)
        return self.local[key]

    def put(self, key, value):
        self.local[key] = value
        self.server.put(self, key, value)

    def invalidate(self, key):
        self.local.pop(key, None)


random.seed(3)
requests = [f"product:{random.randrange(100)}" for _ in range(10_000)]
rows = {f"product:{i}": f"price {i}" for i in range(100)}

server = CacheServer(rows, tracking=False)
start = Clock.ms
for key in requests:
    server.get(None, key)
print(f"server only:       {(Clock.ms - start) / len(requests):.3f} ms a read")

for tracking in (False, True):
    server = CacheServer(rows, tracking)
    a, b = Client(server), Client(server)
    start = Clock.ms
    for key in requests:
        b.get(key)
    print(f"client-side cache: {(Clock.ms - start) / len(requests):.3f} ms a read, tracking {'on ' if tracking else 'off'}", end="; ")
    a.put("product:42", "price 40, on sale")      # another instance of the application changes a price
    print(f"after a's write, b reads {b.get('product:42')!r}")
```

Its output:

```
server only:       1.000 ms a read
client-side cache: 0.011 ms a read, tracking off; after a's write, b reads 'price 42'
client-side cache: 0.011 ms a read, tracking on ; after a's write, b reads 'price 40, on sale'
```

A local hit costs a dictionary lookup, about a microsecond, so with 100 products that all fit in the local cache a read takes about 0.01 ms against 1 ms from the server. Without tracking, `b` keeps serving the old price after `a` changes it, and goes on doing so until something evicts it. With tracking, the server tells `b` to drop its copy, and `b`'s next read gets the new price. The invalidation still takes a network trip to arrive, so for a short time `b` can read the old value: client-side caching narrows the window of staleness but doesn't close it.

### Distributed caching

Finally, let's discuss distributed caching. Often the cache itself needs to be distributed: we use multiple cache nodes to reduce geographic latency and to handle higher workloads. In this setup, the cached data is typically partitioned across nodes, to avoid storing everything everywhere, and replicated, to improve availability and reduce access latency. Distributed caching therefore combines the advantages, and also the complexities, of caching, partitioning, and replication, and requires careful design to manage these trade-offs.


The simplest way to partition is to hash each key and take the remainder by the number of nodes. Every application server computes the same node for a key, so no directory is needed:

```python
import zlib


def node_of(key, nodes):
    """the node that holds a key: a hash of the key, modulo the number of nodes. Python's own hash() of a
    string changes from run to run, and every application server must agree, so we use CRC-32"""
    return nodes[zlib.crc32(key.encode()) % len(nodes)]


keys = [f"user:{i}" for i in range(100_000)]
nodes = ["cache-a", "cache-b", "cache-c", "cache-d"]
before = {key: node_of(key, nodes) for key in keys}
for node in nodes:
    print(f"{node} holds {sum(n == node for n in before.values())} keys")

# the load grows and we add a fifth node
after = {key: node_of(key, nodes + ["cache-e"]) for key in keys}
moved = sum(before[key] != after[key] for key in keys)
print(f"with a fifth node, {moved / len(keys):.0%} of the keys move, and miss until they are cached again")
```

Its output:

```
cache-a holds 25000 keys
cache-b holds 25000 keys
cache-c holds 25000 keys
cache-d holds 25000 keys
with a fifth node, 80% of the keys move, and miss until they are cached again
```

The keys spread evenly, but adding a fifth node changes the remainder of almost every key: 80% of them move to another node, and each of them is a miss until it is loaded again, so the database suddenly takes most of the load. Losing a node is just as bad. Distributed caches therefore use consistent hashing, which moves only the keys of the node that joined or left, and they replicate keys so that a failed node doesn't turn into misses. Both take more code, and the next lesson, [Lesson: Implementing a Distributed Cache](lesson-distributed-caching.md), builds them step by step.

## Summary


Caching is a core technique for improving performance and reducing latency by keeping temporary copies of frequently accessed data close to where it is used. Unlike full replication, caching typically stores only a subset of the data, and it raises important consistency concerns, with cache invalidation being notoriously hard.

Common caching strategies are:

- Cache-aside: the application manages the cache, reading from it first and populating it on misses.
- Read-through: the cache itself fetches missing data from the database.
- Write-through: writes update the cache and the database synchronously, keeping them consistent but increasing write latency.
- Write-behind: writes update the cache immediately and propagate to the database asynchronously, improving performance at the cost of temporary inconsistency and possible data loss.
- Client-side caching: the cache lives inside the application, minimizing network latency but complicating transactions and consistency.
- Distributed caching: cache data is partitioned and replicated across multiple nodes to improve scalability, availability, and geographic latency, inheriting the complexities of both partitioning and replication.


## References

1. Pekka Enberg, _Latency: Reduce delay in software systems_, Manning Publications
2. Roberto Vitillo, _Understanding Distributed Systems: What every developer should know about large distributed applications_
3. Den Odell, _Performance Engineering in Practice_, Manning Publications
4. Rajesh Nishtala et al., _Scaling Memcache at Facebook_, 10th USENIX Symposium on Networked Systems Design and Implementation (NSDI), 2013
