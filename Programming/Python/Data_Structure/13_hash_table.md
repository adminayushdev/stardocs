# Hash Tables

A **hash table** stores key-value pairs by using a hash function to map a key to an index or bucket. Python's `dict` and `set` are hash-table-based collections.

## 1. Hash Function

A hash function converts a hashable key into an integer hash value. The table uses that value to determine where to store or find the item. A good hash function distributes keys across buckets.

Python provides the built-in `hash()` function for hashable objects.

```python
print(hash("python") == hash("python"))
print(hash(42) == hash(42))
```

**Console Output:**

```text
True
True
```

The exact hash value for a string can vary between Python processes and implementations. Do not rely on a particular printed string hash.

## 2. Hash Collisions

A **collision** occurs when different keys map to the same bucket. A hash table must resolve collisions while still checking key equality to distinguish keys.

Common collision-resolution strategies include:

- **Separate chaining:** Store multiple entries in the same bucket, often using a list.
- **Open addressing:** Search for another available slot according to a probing sequence.

These are general hash-table techniques; Python's dictionary implementation details are more specialised and may change between versions.

## 3. Python Dictionary as a Hash Table

```python
student_marks = {
    "Asha": 88,
    "Ravi": 92,
    "Mina": 85
}

print(student_marks["Ravi"])
student_marks["Ravi"] = 95
print(student_marks["Ravi"])
```

**Console Output:**

```text
92
95
```

Dictionary keys must be hashable. In general, an object's hash must remain stable while it is used as a key, and equal objects must have equal hashes.

## 4. Average and Worst-Case Complexity

| Operation | Average case | Worst case (conceptual) |
|---|---:|---:|
| Search / lookup | `O(1)` | `O(n)` |
| Insert | `O(1)` | `O(n)` |
| Delete | `O(1)` | `O(n)` |

Actual performance depends on hash distribution, resizing, and implementation details.

## 5. Applications

- Fast lookups by an identifier.
- Counting frequencies.
- Removing duplicates with sets.
- Caching and memoisation.
- Indexing records by keys.

## 6. Important Points to Remember

1. A hash table maps keys to storage locations using hashes.
2. Different keys can produce collisions.
3. Hashable keys must have stable hash and equality behaviour.
4. Python dictionaries and sets use hashing.
5. Average lookup, insertion, and deletion are typically `O(1)`.
6. Worst-case performance can be `O(n)`.
7. Do not depend on exact hash values across runs.

## 7. Practice Questions

1. Explain how a hash function is used in a hash table.
2. What is a collision?
3. Compare separate chaining and open addressing.
4. Why can a list not be used as a dictionary key?
5. Build a frequency counter for words using a dictionary.
6. Explain average-case and worst-case lookup complexity.

## 8. Quick Revision

| Concept | Summary |
|---|---|
| Hash function | Maps a key to a hash value |
| Bucket | Storage location in a table |
| Collision | Different keys map to the same bucket |
| Python examples | `dict`, `set` |
| Average lookup | `O(1)` |
| Worst-case lookup | `O(n)` |