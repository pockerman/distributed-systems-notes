#  Lesson: Implementing a Distributed Cache

## Overview

[Lesson: Caching](lesson-caching.md) ended with a cache spread over several nodes, each key on the node given by its hash modulo the number of nodes. That spreads the keys evenly, but when a node joins or leaves almost every key changes node, and the database takes the misses. In this lesson we build a distributed cache that avoids this, in two steps:

- consistent hashing, so that a node joining or leaving moves only its own share of the keys;
- replication, so that a node that fails or can't be reached doesn't turn its keys into misses, or into stale reads.

The programs, like those of the previous lesson, run without real servers: the nodes are dictionaries in one process, so that we can count what happens to every key.

## Consistent hashing

Consistent hashing [3] places the nodes and the keys on a ring: the numbers from $0$ to $2^{32} - 1$, with $2^{32} - 1$ followed by $0$ again. A node is placed at the hash of its name and a key at the hash of the key, and a key belongs to the first node clockwise from it. When a node joins, it takes over the keys between its point and the point before it, all of which were the next node's; when it leaves, its keys go to the next node. No other key moves.

With one point per node, the arcs between the points are of random length, and so are the nodes' shares of the keys. The remedy is to give each node many points, called virtual nodes: the node's share is then the sum of many arcs, which varies much less. The ring is a sorted list of points, and `bisect` finds the first point past a key in $O(\log n)$:

```python
import bisect
import hashlib


def position(name):
    """a point on the ring, from 0 to 2**32 - 1: the first four bytes of the name's MD5. Any hash will do
    that spreads names evenly and that every application server computes the same"""
    return int.from_bytes(hashlib.md5(name.encode()).digest()[:4], "big")


class HashRing:
    """consistent hashing: each node owns `vnodes` points on the ring, and a key belongs to the first
    node clockwise from the key's own point"""
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes = vnodes
        self.points = []          # sorted, so that bisect finds the next point
        self.owners = {}          # point -> node
        for node in nodes:
            self.add(node)

    def add(self, node):
        for i in range(self.vnodes):
            point = position(f"{node}#{i}")
            bisect.insort(self.points, point)
            self.owners[point] = node

    def remove(self, node):
        for i in range(self.vnodes):
            point = position(f"{node}#{i}")
            self.points.remove(point)
            del self.owners[point]

    def node_for(self, key):
        i = bisect.bisect(self.points, position(key)) % len(self.points)   # past the last point: wrap around
        return self.owners[self.points[i]]


keys = [f"user:{i}" for i in range(100_000)]
nodes = ["cache-a", "cache-b", "cache-c", "cache-d"]

print("keys per node, as a share of a fair quarter:")
for vnodes in (1, 10, 100, 1000):
    ring = HashRing(nodes, vnodes)
    count = {node: 0 for node in nodes}
    for key in keys:
        count[ring.node_for(key)] += 1
    shares = "  ".join(f"{count[node] / (len(keys) / len(nodes)):4.2f}" for node in nodes)
    print(f"  {vnodes:4d} points a node: {shares}")

ring = HashRing(nodes)
before = {key: ring.node_for(key) for key in keys}

ring.add("cache-e")
after = {key: ring.node_for(key) for key in keys}
moved = [key for key in keys if before[key] != after[key]]
print(f"add cache-e:    {len(moved) / len(keys):.0%} of the keys move, "
      f"all of them to cache-e: {all(after[key] == 'cache-e' for key in moved)}")

ring.remove("cache-e")
ring.remove("cache-b")
after = {key: ring.node_for(key) for key in keys}
moved = [key for key in keys if before[key] != after[key]]
print(f"remove cache-b: {len(moved) / len(keys):.0%} of the keys move, "
      f"all of them from cache-b: {all(before[key] == 'cache-b' for key in moved)}")
```

Its output:

```
keys per node, as a share of a fair quarter:
     1 points a node: 1.26  0.91  0.48  1.36
    10 points a node: 0.74  0.90  0.94  1.42
   100 points a node: 1.10  0.84  0.98  1.09
  1000 points a node: 0.96  1.03  1.01  1.00
add cache-e:    19% of the keys move, all of them to cache-e: True
remove cache-b: 21% of the keys move, all of them from cache-b: True
```

With one point per node, one node holds half its fair share of the keys and another more than a third above it. With 100 points no share is more than 16% from a fair one, and with 1,000 no more than 4%, at the price of a larger ring, though finding a key among 4,000 points still takes only about a dozen comparisons. Adding a fifth node moves 19% of the keys, about the fifth it should hold, and all of them go to the new node. Removing a node moves only the keys it held. With the modulo hashing of the previous lesson, adding the fifth node moved 80%.

Memcached clients use consistent hashing in this way. Redis Cluster uses a variant: it hashes each key to one of 16,384 fixed slots, and assigns the slots to nodes, so moving load is moving whole slots from one node to another.

## Replication and failures

Consistent hashing limits how many keys a failed node takes with it, but those keys are still lost: each is a miss until it is loaded again, and if the cache was holding the database up, the database may not take the extra load. We therefore keep each key on several nodes, its replicas: the first $R$ different nodes clockwise from the key, as in Amazon's Dynamo [4].

Replicas bring their own problem. A node can be cut off by a network partition while it is alive and keeps its data. The clients stop using it, a write updates the other replicas, and when the partition heals the node is back with the old value. To tell which copy is newer, the database gives every row a version, which each write increments, and the cache stores the version with the value. A read asks all of a key's replicas, keeps the newest version, and writes it back to any replica that was missing it or had an older one. Dynamo calls this read repair [4].

The program below puts this together in `DistributedCache`, the client library that each application server would use. Writes are write-through, to the database and then to every replica. `crash` takes a node off the ring and empties it, as a restarted process loses its memory. `disconnect` and `reconnect` take it off the ring and put it back with what it held, as a partition does. The program reads 1,000 users with one and with two replicas, crashing a node before the last 10,000 reads, and then cuts off the node that holds `user:1` while `user:1` is written:

```python
import bisect
import hashlib
import random


def position(name):
    return int.from_bytes(hashlib.md5(name.encode()).digest()[:4], "big")


class HashRing:
    """the ring of the previous section, repeated so that this program runs on its own, and with
    nodes_for, which gives the first `count` different nodes clockwise from the key: its replicas"""
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes, self.points, self.owners = vnodes, [], {}
        for node in nodes:
            self.add(node)

    def add(self, node):
        for i in range(self.vnodes):
            point = position(f"{node}#{i}")
            bisect.insort(self.points, point)
            self.owners[point] = node

    def remove(self, node):
        for i in range(self.vnodes):
            point = position(f"{node}#{i}")
            self.points.remove(point)
            del self.owners[point]

    def nodes_for(self, key, count):
        start = bisect.bisect(self.points, position(key))
        found = []
        for j in range(len(self.points)):
            node = self.owners[self.points[(start + j) % len(self.points)]]
            if node not in found:
                found.append(node)
                if len(found) == count:
                    break
        return found


class Database:
    """the source of truth. Every row has a version, which each write increments"""
    def __init__(self, rows):
        self.rows = {key: (1, value) for key, value in rows.items()}
        self.queries = 0

    def get(self, key):
        self.queries += 1
        return self.rows[key]

    def put(self, key, value):
        self.queries += 1
        version = self.rows[key][0] + 1
        self.rows[key] = (version, value)
        return version


class CacheNode:
    """one cache server: a dictionary of key -> (version, value)"""
    def __init__(self, name):
        self.name, self.items = name, {}


class DistributedCache:
    """the client library the application servers use: it finds a key's replicas on the ring, reads them
    all, keeps the newest version, and puts it on any replica that is missing it or has an older one"""
    def __init__(self, names, db, replicas):
        self.nodes = {name: CacheNode(name) for name in names}
        self.ring, self.db, self.replicas = HashRing(names), db, replicas

    def _replicas(self, key):
        return [self.nodes[name] for name in self.ring.nodes_for(key, self.replicas)]

    def get(self, key):
        replicas = self._replicas(key)
        held = [node.items[key] for node in replicas if key in node.items]
        newest = max(held) if held else self.db.get(key)   # (version, value): the highest version wins
        for node in replicas:
            if node.items.get(key) != newest:
                node.items[key] = newest                   # fill a miss, or repair a stale copy
        return newest[1]

    def put(self, key, value):
        version = self.db.put(key, value)                  # write-through, to every replica
        for node in self._replicas(key):
            node.items[key] = (version, value)

    # what the cluster's failure detector tells the clients
    def crash(self, name):
        """the node dies and loses its memory; the clients take it off the ring"""
        self.ring.remove(name)
        self.nodes[name].items = {}

    def disconnect(self, name):
        """a network partition: the clients can't reach the node and take it off the ring, but it is alive
        and keeps what it holds"""
        self.ring.remove(name)

    def reconnect(self, name):
        self.ring.add(name)


random.seed(4)
rows = {f"user:{i}": f"profile {i}" for i in range(1000)}
requests = [f"user:{random.randrange(1000)}" for _ in range(30_000)]
nodes = ["cache-a", "cache-b", "cache-c", "cache-d"]

print("database queries for 10,000 reads of 1,000 users:")
for replicas in (1, 2):
    db = Database(rows)
    cache = DistributedCache(nodes, db, replicas)
    queries = []
    for phase in range(3):
        if phase == 1:
            stored = sum(len(node.items) for node in cache.nodes.values())
        if phase == 2:
            cache.crash("cache-b")
        before = db.queries
        for key in requests[phase * 10_000:(phase + 1) * 10_000]:
            cache.get(key)
        queries.append(db.queries - before)
    print(f"  {replicas} replica{'s' if replicas > 1 else ' '}: cold {queries[0]:4d}, warm {queries[1]:4d}, "
          f"after cache-b crashes {queries[2]:4d}; the nodes hold {stored} items")

print("a partition hides the node that holds user:1 while user:1 changes:")
for replicas in (1, 2):
    db = Database(rows)
    cache = DistributedCache(nodes, db, replicas)
    cache.get("user:1")
    first = cache._replicas("user:1")[0].name
    cache.disconnect(first)
    cache.put("user:1", "profile 1, new email")    # goes to the replicas that are left
    cache.reconnect(first)                         # comes back with the old profile
    print(f"  {replicas} replica{'s' if replicas > 1 else ' '}: {first} comes back, and a read gives {cache.get('user:1')!r}")
```

Its output:

```
database queries for 10,000 reads of 1,000 users:
  1 replica : cold 1000, warm    0, after cache-b crashes  199; the nodes hold 1000 items
  2 replicas: cold 1000, warm    0, after cache-b crashes    0; the nodes hold 2000 items
a partition hides the node that holds user:1 while user:1 changes:
  1 replica : cache-d comes back, and a read gives 'profile 1'
  2 replicas: cache-d comes back, and a read gives 'profile 1, new email'
```

With one replica, the crash of `cache-b` costs about a fifth of the keys: 199 misses go to the database. With two, every key that `cache-b` held is also on the next node, so there are no misses at all, and the nodes hold twice as many items: replication trades memory for availability. In the partition, a single replica returns the old profile when `cache-d` comes back, and keeps returning it until a time-to-live expires or something deletes it. With two replicas the read sees both versions, returns the new one and repairs `cache-d`.

This version is simple and leaves out what a production cache has to handle:

- Reading every replica makes a read as slow as the slowest replica. Systems such as Dynamo and Cassandra read and write a quorum instead: with $R$ replicas, writing to $W$ and reading from $Q$ of them with $W + Q > R$ guarantees that a read sees the latest write [4].
- A partition can hide all of a key's replicas, and then nothing in the cache knows about the newer version. A time-to-live on every item bounds how long such a stale copy lives.
- Here every client learns at once that a node is down. In practice the clients detect failures themselves, with timeouts and health checks, and can disagree for a while about which nodes are on the ring.
- Moving keys when a node joins is a wave of misses on the new node. Some systems copy the keys to it before they route reads to it.

## Summary

A distributed cache partitions the keys over its nodes and replicates them for availability. Hashing a key modulo the number of nodes spreads the keys evenly but moves almost all of them whenever a node joins or leaves. Consistent hashing places nodes and keys on a ring and gives each key to the next node clockwise, so a change moves only the keys of the node that joined or left; giving each node many virtual nodes evens out the shares. Keeping each key on the next $R$ nodes means a crashed node causes no misses, at $R$ times the memory. A node cut off by a partition can come back with stale data; storing the database's version with each value, reading all replicas and repairing the older copies returns the newest value. Production systems add quorums, time-to-live, failure detection and data migration on top of these ideas.

## References

1. Pekka Enberg, _Latency: Reduce delay in software systems_, Manning Publications
2. Roberto Vitillo, _Understanding Distributed Systems: What every developer should know about large distributed applications_
3. David Karger, Eric Lehman, Tom Leighton, Rina Panigrahy, Matthew Levine and Daniel Lewin, _Consistent Hashing and Random Trees: Distributed Caching Protocols for Relieving Hot Spots on the World Wide Web_, 29th ACM Symposium on Theory of Computing (STOC), 1997
4. Giuseppe DeCandia et al., _Dynamo: Amazon's Highly Available Key-value Store_, 21st ACM Symposium on Operating Systems Principles (SOSP), 2007
