# Static Array

| Type | Language | Difficulty | Used by |
|------|----------|------------|---------|
| Data structure from scratch | C++ | Easy | Stack using Array, Queue using Array |

## Summary

A **static array** is a fixed number of slots that sit next to each other in memory. Its **capacity is decided once and never changes**. It still keeps a count (`length`) of how many slots hold real data, so it supports append, insert, remove and search on top of plain `int arr[N]`.

- `arr[i]` is O(1), because the address is just `start + i × sizeof(int)`.
- Adding or removing anywhere except the end is O(n), because elements must **shift** to keep the data contiguous.
- When it's full, it's full. It never grows. Growing is what a dynamic array (`std::vector`) adds on top.

```
CAPACITY = 8
 index:   0    1    2    3    4    5    6    7
        [10] [15] [30] [  ] [  ] [  ] [  ] [  ]
        └── length = 3 ──┘└────── spare ──────┘
```

---

## Design Interface

```cpp
class StaticArray {
public:
    int  size() const;              // number of elements stored
    int  capacity() const;          // total slots (fixed)
    bool empty() const;
    bool full() const;

    int  get(int i) const;          // read element i
    void set(int i, int x);         // overwrite element i

    bool pushBack(int x);           // append at the end
    int  popBack();                 // remove and return the last element
    bool insertAt(int i, int x);    // insert at index i, shifting the rest right
    int  removeAt(int i);           // remove index i, shifting the rest left
    int  indexOf(int x) const;      // first index of x, or -1

    void print() const;
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `get(i)`, `set(i, x)` | value / nothing | `i < 0` or `i >= length` | throws `out_of_range` |
| `pushBack(x)` | `true` if added | array is full | returns `false` |
| `popBack()` | removed value | array is empty | throws `out_of_range` |
| `insertAt(i, x)` | `true` if added | full, or `i < 0`, or `i > length` | returns `false` |
| `removeAt(i)` | removed value | `i < 0` or `i >= length` | throws `out_of_range` |
| `indexOf(x)` | index | not found | returns `-1` |

> **Why both `false` and throwing?** "Full" is an expected situation the caller can handle, so it's a return value. Reading an index that doesn't exist is a programming error, so it throws. In an interview, say which convention you picked and stick to it.

---

## Approach

### 1. Choose the state

| Field | Meaning |
|-------|---------|
| `int arr[CAPACITY]` | the fixed block of slots; lives inside the object, so no `new` / `delete` |
| `int length` | how many slots are in use; starts at `0` |

**Invariant (must be true after every method):** `0 ≤ length ≤ CAPACITY`, slots `[0, length)` are real data, and slots `[length, CAPACITY)` are garbage you never read.

### 2. Reading and writing: `get`, `set`

1. Check `0 ≤ i < length`. Note that the bound is `length`, not `CAPACITY`. Spare slots aren't elements.
2. Read or write `arr[i]`.

### 3. The end of the array: `pushBack`, `popBack`

- **pushBack:** if full, return `false`. Otherwise write `arr[length]`, then `length++`. Written together: `arr[length++] = x`.
- **popBack:** if empty, throw. Otherwise `length--`, then return `arr[length]`. Written together: `return arr[--length]`. The value isn't erased, it just stops counting.

### 4. The middle: `insertAt` (shift right)

To insert at index `i`, every element from `i` to the end moves one slot right to make a gap.

1. Reject if full, or if `i` isn't in `[0, length]`. Note that `i == length` is allowed, which is the same as appending.
2. **Loop from the end backwards:** `for j = length down to i + 1: arr[j] = arr[j - 1]`.
3. Write `arr[i] = x`, then `length++`.

```
insertAt(1, 15) on [10][20][30][  ]

j = 3:  arr[3] = arr[2]   → [10][20][30][30]
j = 2:  arr[2] = arr[1]   → [10][20][20][30]
write:  arr[1] = 15       → [10][15][20][30]     length 3 → 4
```

> ⚠️ **Why backwards?** Going forwards, `arr[2] = arr[1]` would overwrite 30 before it has moved, and you'd end up with `[10][20][20][20]`.

### 5. The middle: `removeAt` (shift left)

To remove index `i`, every element after it moves one slot left to close the gap.

1. Reject if `i` isn't in `[0, length)`.
2. Save `removed = arr[i]`.
3. **Loop from the front forwards:** `for j = i up to length - 2: arr[j] = arr[j + 1]`.
4. `length--`, then return `removed`.

```
removeAt(2) on [10][15][20][30]

save:   removed = 20
j = 2:  arr[2] = arr[3]   → [10][15][30][30]
length 4 → 3              → [10][15][30]          (old arr[3] is now spare)
```

### 6. Search: `indexOf`

Scan `0 … length-1` and return the first match, or `-1` if there isn't one. Don't scan up to `CAPACITY`, because spare slots hold garbage that could match by accident.

### Edge cases to test

- `get` / `set` / `removeAt` on an index `≥ length` (but `< CAPACITY`) must still fail.
- `insertAt(length, x)` works like `pushBack`. `insertAt(0, x)` shifts everything.
- `pushBack` on a full array returns `false` and leaves the array unchanged.
- `popBack` / `removeAt` on an empty array.

---

## Final Code

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

class StaticArray {
private:
    static constexpr int CAPACITY = 8;  // fixed forever: decided at compile time
    int arr[CAPACITY];                  // lives inside the object: no heap, no new/delete
    int length = 0;                     // how many slots are in use

public:
    int size() const     { return length; }
    int capacity() const { return CAPACITY; }
    bool empty() const   { return length == 0; }
    bool full() const    { return length == CAPACITY; }

    // O(1)
    int get(int i) const {
        if (i < 0 || i >= length) throw out_of_range("bad index");
        return arr[i];
    }

    // O(1)
    void set(int i, int x) {
        if (i < 0 || i >= length) throw out_of_range("bad index");
        arr[i] = x;
    }

    // O(1)
    bool pushBack(int x) {
        if (full()) return false;
        arr[length++] = x;
        return true;
    }

    // O(1)
    int popBack() {
        if (empty()) throw out_of_range("pop from empty array");
        return arr[--length];
    }

    // O(n): shift right, going from the END backwards
    bool insertAt(int i, int x) {
        if (full() || i < 0 || i > length) return false;
        for (int j = length; j > i; j--)
            arr[j] = arr[j - 1];
        arr[i] = x;
        length++;
        return true;
    }

    // O(n): shift left, going from the FRONT forwards
    int removeAt(int i) {
        if (i < 0 || i >= length) throw out_of_range("bad index");
        int removed = arr[i];
        for (int j = i; j < length - 1; j++)
            arr[j] = arr[j + 1];
        length--;
        return removed;
    }

    // O(n)
    int indexOf(int x) const {
        for (int i = 0; i < length; i++)
            if (arr[i] == x) return i;
        return -1;
    }

    void print() const {
        cout << "[";
        for (int i = 0; i < length; i++) cout << arr[i] << (i + 1 < length ? ", " : "");
        cout << "]  size " << length << " / capacity " << CAPACITY << '\n';
    }
};

int main() {
    StaticArray a;
    a.pushBack(10); a.pushBack(20); a.pushBack(30);
    a.print();                      // [10, 20, 30]  size 3 / capacity 8

    a.insertAt(1, 15);
    a.print();                      // [10, 15, 20, 30]  size 4 / capacity 8

    cout << a.removeAt(2) << '\n';  // 20
    a.print();                      // [10, 15, 30]  size 3 / capacity 8

    cout << a.indexOf(30) << '\n';  // 2
    cout << a.indexOf(99) << '\n';  // -1
    cout << a.popBack() << '\n';    // 30
    a.print();                      // [10, 15]  size 2 / capacity 8

    for (int i = 0; i < 10; i++)
        if (!a.pushBack(i)) cout << "full, can't push " << i << '\n';   // fails for i = 6, 7, 8, 9

    try { a.get(8); }
    catch (const out_of_range& e) { cout << "error: " << e.what() << '\n'; }   // error: bad index
}
```

---

## Complexity

| Operation | Time | Why |
|-----------|------|-----|
| `get`, `set`, `size`, `empty`, `full` | O(1) | Direct address / a stored field |
| `pushBack`, `popBack` | O(1) | Only the end changes; nothing shifts |
| `insertAt`, `removeAt` | O(n) | Up to n elements shift one slot |
| `indexOf` | O(n) | Unsorted, so every slot may be checked |
| Space | O(CAPACITY) | Reserved up front, even when empty |

## Key Takeaways

- **Bounds use `length`, not `CAPACITY`.** Spare slots exist in memory but aren't elements.
- **Insert shifts right, so loop backwards. Remove shifts left, so loop forwards.** The wrong direction copies one value over the rest.
- **Removing from the end is free.** `popBack` just decrements `length`. That's why stacks are built on the end of an array.
- **Static → dynamic:** the only change is in `pushBack` when full. Instead of returning `false`, a dynamic array allocates a block twice the size, copies the elements over, frees the old block, and then writes. That needs `int* arr` on the heap instead of `int arr[CAPACITY]`. See [Dynamic Array](dynamic_array.md).

**Next:** [Dynamic Array](dynamic_array.md)
