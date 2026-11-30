# Dynamic Array

| Type | Language | Difficulty | Builds on | Problem |
|------|----------|------------|-----------|---------|
| Data structure from scratch | C++ | Easy → Medium | [Static Array](static_array.md) | [NeetCode: Design Dynamic Array](https://neetcode.io/problems/dynamicArray) |

## Summary

A **dynamic array** is a static array that **grows when it's full**. This is what `std::vector` is. The elements still sit next to each other, so `arr[i]` is still O(1). The difference is in the push: when there's no room left, the array

1. allocates a new block **twice as big** on the heap,
2. copies every element across,
3. frees the old block,
4. and then writes the new element.

That copy is O(n), but it happens so rarely that `pushback` is **amortized O(1)**.

```
pushback(5) on a full array:

old block:  [1][2][3][4]            size 4, capacity 4  → full
new block:  [1][2][3][4][5][ ][ ][ ] size 5, capacity 8
```

**Static vs dynamic in one line:** a static array's `pushBack` returns `false` when full. A dynamic array's `pushback` calls `resize()` and carries on. For that to work, the data must live on the **heap** (`int* arr`), because a heap block can be swapped for a bigger one and an array inside the object can't.

---

## Design Interface

The interface from NeetCode's *Design Dynamic Array*:

```cpp
class DynamicArray {
public:
    DynamicArray(int capacity);  // empty array with this starting capacity (> 0)

    int  get(int i);             // element at index i
    void set(int i, int n);      // overwrite index i with n
    void pushback(int n);        // append n, growing if full
    int  popback();              // remove and return the last element
    void resize();               // double the capacity
    int  getSize();              // number of elements
    int  getCapacity();          // number of slots in the current block
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `DynamicArray(cap)` | – | `cap <= 0` | throws `invalid_argument` |
| `get(i)`, `set(i, n)` | value / nothing | `i < 0` or `i >= size` | throws `out_of_range` |
| `pushback(n)` | nothing | none | always works: it grows |
| `popback()` | removed value | array is empty | throws `out_of_range` |
| `resize()` | nothing | none | always doubles |

> NeetCode guarantees valid indices and never pops an empty array, so the checks aren't needed to pass. They're here because an interviewer will ask what happens on bad input.

Because the class owns heap memory, it also needs the **rule of three**: a destructor, a copy constructor and a copy assignment operator. See step 5 below.

---

## Approach

### 1. Choose the state

| Field | Meaning |
|-------|---------|
| `int* arr` | pointer to the current heap block (`new int[capacity]`) |
| `int size` | slots in use |
| `int capacity` | slots in the current block |

**Invariant:** `0 ≤ size ≤ capacity`, slots `[0, size)` are real data, and slots `[size, capacity)` are spare garbage.

### 2. Simple methods: same as the static array

- **Constructor:** `arr = new int[capacity]`, `size = 0`.
- **`get` / `set`:** check `0 ≤ i < size`, then read or write `arr[i]`.
- **`popback`:** check not empty, then `return arr[--size]`. The slot stays allocated. Nothing shrinks.
- **`getSize` / `getCapacity`:** return the field.

### 3. `pushback(n)`: grow first if full

1. If `size == capacity`, call `resize()`.
2. `arr[size++] = n`.

The check is the whole difference from the static array.

### 4. `resize()`: the important part

```
1. newCapacity = capacity * 2
2. bigger = new int[newCapacity]          // allocate the new block
3. copy arr[0 .. size-1] into bigger      // the O(n) step: copy size, NOT capacity
4. delete[] arr                           // free the old block
5. arr = bigger; capacity = newCapacity   // point at the new block
```

> ⚠️ **Order matters.** If you `delete[] arr` before copying, the data is gone. If you forget `delete[]`, every resize leaks the old block. If you copy `capacity` elements, you copy garbage, and anything past `size` was never written.

### 5. Owning heap memory: the rule of three

A plain `int arr[8]` cleans itself up. A `new int[...]` block doesn't, so the class has to manage it:

| Function | Why it's needed |
|----------|-----------------|
| **Destructor** `~DynamicArray()` | `delete[] arr`, or the block leaks when the object dies |
| **Copy constructor** | The default copies the **pointer**, so both objects share one block and both `delete[]` it: a double free. Allocate a new block and copy the elements (a **deep copy**). |
| **Copy assignment** `operator=` | Same problem, plus the old block of the left-hand side must be freed. Allocate and copy first, then free the old block, and handle `a = a`. |

> **Shortcut in an interview:** if copying isn't needed, write `DynamicArray(const DynamicArray&) = delete;` and the same for `operator=`. It stops the double free with two lines. Say that this is what you're doing.

### 6. Why `pushback` is amortized O(1)

Start at capacity 1 and push n elements. A copy happens when the array is full, at sizes 1, 2, 4, 8, …, n/2:

```
copies = 1 + 2 + 4 + … + n/2  <  n
```

Add the n writes, and n pushes cost **less than 2n** in total, so each push is **O(1) on average**. A single push that triggers a resize is still O(n). "Amortized" means the average over the whole sequence is guaranteed, not that every call is fast.

> **Why ×2 and not +10?** Growing by a fixed +k copies at k, 2k, 3k, …, n, which is about n²/2k copies in total, so O(n) per push. **Only multiplying by a constant factor gives amortized O(1).** GCC and Clang use ×2, and MSVC uses ×1.5.

### Edge cases to test

- Start with capacity 1 and push several times. It should resize at sizes 1, 2, 4, …
- `get` / `set` on an index `≥ size` but `< capacity` must fail. Spare slots aren't elements.
- `popback` until empty, then once more.
- Copy an array, change the copy, and check that the original didn't change (deep copy).

---

## Final Code

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

class DynamicArray {
private:
    int* arr;
    int size;
    int capacity;

public:
    DynamicArray(int capacity) : size(0), capacity(capacity) {
        if (capacity <= 0) throw invalid_argument("capacity must be > 0");
        arr = new int[capacity];
    }

    // ---- rule of three: this class owns heap memory ----
    ~DynamicArray() { delete[] arr; }

    DynamicArray(const DynamicArray& other)                  // deep copy
        : arr(new int[other.capacity]), size(other.size), capacity(other.capacity) {
        for (int i = 0; i < size; i++) arr[i] = other.arr[i];
    }

    DynamicArray& operator=(const DynamicArray& other) {
        if (this == &other) return *this;                   // a = a
        int* fresh = new int[other.capacity];               // allocate + copy first,
        for (int i = 0; i < other.size; i++) fresh[i] = other.arr[i];
        delete[] arr;                                       // then free the old block
        arr = fresh;
        size = other.size;
        capacity = other.capacity;
        return *this;
    }

    // ---- interface ----
    // O(1)
    int get(int i) {
        if (i < 0 || i >= size) throw out_of_range("bad index");
        return arr[i];
    }

    // O(1)
    void set(int i, int n) {
        if (i < 0 || i >= size) throw out_of_range("bad index");
        arr[i] = n;
    }

    // amortized O(1)
    void pushback(int n) {
        if (size == capacity) resize();                     // full: grow first
        arr[size++] = n;
    }

    // O(1)
    int popback() {
        if (size == 0) throw out_of_range("pop from empty array");
        return arr[--size];                                 // slot stays allocated
    }

    // O(n)
    void resize() {
        int newCapacity = capacity * 2;
        int* bigger = new int[newCapacity];
        for (int i = 0; i < size; i++) bigger[i] = arr[i];  // copy size, not capacity
        delete[] arr;
        arr = bigger;
        capacity = newCapacity;
    }

    int getSize()     { return size; }
    int getCapacity() { return capacity; }
};

int main() {
    DynamicArray a(1);
    a.pushback(1);                                     // size 1, capacity 1
    a.pushback(2);                                     // full → resize to 2
    a.pushback(3);                                     // full → resize to 4
    cout << a.getSize() << ' ' << a.getCapacity() << '\n';   // 3 4

    cout << a.get(1) << '\n';                          // 2
    a.set(1, 20);
    cout << a.get(1) << '\n';                          // 20
    cout << a.popback() << '\n';                       // 3
    cout << a.getSize() << ' ' << a.getCapacity() << '\n';   // 2 4  (capacity never shrinks)

    DynamicArray b = a;                                // deep copy
    b.set(0, 100);
    cout << a.get(0) << ' ' << b.get(0) << '\n';       // 1 100  (a is unchanged)

    int lastCap = a.getCapacity();
    for (int i = 0; i < 10; i++) {
        a.pushback(i);
        if (a.getCapacity() != lastCap) {
            cout << "size " << a.getSize() << " -> capacity " << a.getCapacity() << '\n';
            lastCap = a.getCapacity();
        }
    }
    // size 5 -> capacity 8
    // size 9 -> capacity 16

    try { a.get(12); }
    catch (const out_of_range& e) { cout << "error: " << e.what() << '\n'; }   // error: bad index
}
```

---

## Complexity

| Operation | Time | Why |
|-----------|------|-----|
| `get`, `set`, `getSize`, `getCapacity` | O(1) | Direct address / a stored field |
| `pushback` | **amortized O(1)**; O(n) on the push that resizes | Copies add up to less than n over n pushes |
| `popback` | O(1) | Never shrinks, never copies |
| `resize` | O(n) | Copies `size` elements |
| Copy constructor / assignment | O(n) | Deep copy |
| Space | O(capacity), at most about 2 × size | Up to half the block can be spare after a resize |

## Key Takeaways

- **Dynamic = static + `resize()` when full.** Everything else is the same code.
- **`resize`: allocate → copy `size` elements → `delete[]` old → repoint.** Do it in that order.
- **Multiply, don't add.** ×2 growth gives amortized O(1). +k growth gives O(n) per push.
- **Own heap memory → rule of three.** Write a destructor, a deep-copy constructor and a copy assignment operator, or `= delete` the copies.
- **Follow-up: shrinking.** Halve the capacity when the array is **¼ full**, not ½. At ½, a push/pop/push/pop sequence right at the boundary would resize on every call.
- **How `std::vector` differs:** it's a template, it **moves** elements during a resize instead of copying them, and it builds elements only when they're added (`reserve` vs `resize`). It also has a move constructor (the rule of five).

**Previous:** [Static Array](static_array.md) · **Next:** [Stack using Array](stack_using_array.md)
