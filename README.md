# Hash-table-project

## Overview
This project implements a hash table using open addressing with double hashing.  
It supports insertion, lookup, deletion, resizing, and iteration similar to Python dictionaries.

## Features
- Open addressing with double hashing
- Dynamic resizing at load factor 0.5
- Dictionary-like operations (`[]` syntax)
- Utility methods: `keys()`, `values()`, `items()`, `update()`, `clear()`
- Duplicate detection and string permutation search functions

## Classes

### HashNode
Represents an entry in the hash table.
- Stores a `key`, `value`, and a `deleted` flag for lazy deletion.
- Supports equality comparison and in-place addition for merging values.

### HashTable
Implements the hash table with double hashing and open addressing.
- Handles collisions using two independent hash functions (`_hash_1` and `_hash_2`).
- Automatically grows when the load factor exceeds 0.5.
- Provides standard dictionary operations:
  - Insert, update, retrieve, delete
  - Check membership (`in`)
  - Access keys, values, and items
- Includes helper methods like `_grow()`, `_get()`, `_insert()`, and `_delete()`.

## Functions

### display_duplicates(data: List[List[str]], filenames: List[str]) -> HashTable
Finds duplicate entries (e.g., images) across multiple files.
- Returns a HashTable mapping filenames to lists of duplicate filenames.

### generate_fan_chant(fan_chant: str, chant_words: List[str]) -> List[int]
Finds all starting indices in `fan_chant` where any permutation of `chant_words` appears.

## Example
```python
ht = HashTable()
ht["apple"] = 5
ht["banana"] = 10

print(ht["apple"])       # 5
print("banana" in ht)    # True

ht.clear()
print(len(ht))           # 0
