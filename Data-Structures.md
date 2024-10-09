| Data Structure | Implementation   | Access | Search | Insert | Delete | Notes |
|----------------|------------------|--------|--------|--------|--------|-------|
| **`list`**    | Dynamic Array    | O(1)   | O(n)   | O(1)*  | O(n)   | *Amortized O(1) for appending, as Python lists dynamically resize. |
| **`tuple`**   | Dynamic Array    | O(1)   | O(n)   | N/A    | N/A    | Immutable; no insert or delete operations. |
| **`set`**     | Hash Table       | N/A    | O(1)   | O(1)   | O(1)   | Unordered, unique elements. |
| **`dict`**    | Hash Table       | N/A    | O(1)   | O(1)   | O(1)   | Key-value pairs, unordered until Python 3.7. |
| **`str`**     | Dynamic Array    | O(1)   | O(n)   | N/A    | N/A    | Immutable, slicing O(k), where k is the length of the slice. |
| **`deque`**   | Doubly Linked List | O(1) | O(n)   | O(1)*  | O(1)*  | *O(1) for insert/delete at both ends; from `collections` module. |
| **`heapq`**   | Binary Heap      | N/A    | O(n)   | O(log n) | O(log n) | Min-heap implementation in `heapq` for priority queue use. |
| **`defaultdict`** | Hash Table   | N/A    | O(1)   | O(1)   | O(1)   | Like a `dict`, but provides a default value for non-existent keys. |
| **`OrderedDict`** | Hash Table + Doubly Linked List | N/A | O(1) | O(1) | O(1) | Maintains insertion order (efficiently) even on deletion. |

### Notes:
- **Dynamic Array**: Python lists and tuples are implemented as dynamic arrays, which handle resizing internally.
- **Hash Table**: Sets and dictionaries in Python are backed by hash tables, providing **O(1)** average time complexity for most operations.
- **Linked List**: Python does not have a built-in linked list, but `collections.deque` is a doubly linked list, efficient for dequeuing and appending on both ends.
- **Binary Heap**: The `heapq` module in Python provides a binary heap, optimized for quick minimum retrieval.