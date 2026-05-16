# @data/linked-hash-map

[![@data/linked-hash-map](https://img.shields.io/badge/zorb-%40data%2Flinked--hash--map-blue)](https://zorbs.io)

**Insertion-order preserving hash map for Zeta**

Ported from [linked-hash-map v0.5.6](https://github.com/contain-rs/linked-hash-map).

A hash map that remembers the order in which keys were inserted — like Python's `dict`, JavaScript's `Map`, or Rust's `indexmap`. Essential for **nour BSV toolkit** transaction validation ordering.

## Why LinkedHashMap?

In blockchain transaction processing, the order of inputs and outputs matters. `LinkedHashMap` gives you the O(1) lookups of a hash map with deterministic insertion-order iteration:

- ✅ **Deterministic order** — iterate in insertion sequence
- ✅ **O(1) get/insert/remove** — via hash index
- ✅ **front()/back()** — peek oldest or newest entry
- ✅ **to_front()/to_back()** — reorder entries for LRU/LFU patterns

## Installation

```toml
[dependencies]
"@data/linked-hash-map" = "0.5.6"
```

## Usage

```zeta
const LinkedHashMap = @import("@data/linked-hash-map");

// Create and populate
let map = LinkedHashMap::<string, i64>::new();
map.insert("alice", 100);
map.insert("bob", 200);
map.insert("charlie", 300);

// O(1) lookup
const balance = map.get("bob"); // 200

// Insertion order preserved
for (key, value) in map.iter() {
    // alice -> bob -> charlie
}

// Front is oldest, back is newest
const (first_key, first_val) = map.front();  // ("alice", 100)
const (last_key, last_val) = map.back();     // ("charlie", 300)

// Promote to front (LRU pattern)
map.to_front("bob");  // bob is now first

// Demote to back
map.to_back("alice"); // alice is now last

// Remove entry
map.remove("charlie");
```

## API

| Method | Description |
|--------|-------------|
| `new()` | Create empty map |
| `with_capacity(n)` | Create with pre-allocated space |
| `insert(k, v)` | Insert key-value, returns old value if exists |
| `get(k)` | O(1) lookup by key |
| `get_mut(k)` | Mutable reference to value |
| `contains_key(k)` | Check if key exists |
| `remove(k)` | Remove by key, returns value |
| `front()` | Peek oldest entry (first inserted) |
| `back()` | Peek newest entry (last inserted) |
| `to_front(k)` | Move entry to front (oldest) |
| `to_back(k)` | Move entry to back (newest) |
| `len()` | Number of entries |
| `is_empty()` | True if empty |
| `clear()` | Remove all entries |
| `iter()` | Ordered iterator |

## Implementation

Uses a `Vec<(K, V)>` for ordered storage plus a `HashMap<K, usize>` for O(1) index lookups. Insertion is amortized O(1). Move-to-front/back is O(n) due to the shift. For very large maps, consider a tree-based ordered map instead.

## nour Integration

`LinkedHashMap` powers transaction input/output ordering in the **nour BSV toolkit** — ensuring deterministic validation order for UTXO processing.

## License

MIT — see [LICENSE](LICENSE)
