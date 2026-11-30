# Queue using Array (Circular Queue)

| Type | Language | Difficulty | Builds on |
|------|----------|------------|-----------|
| Data structure from scratch | C++ | Easy → Medium | [Static Array](static_array.md) |

## Summary

A **queue** is **FIFO: first in, first out**, like a line at a ticket counter. People join at the **back** and leave from the **front**.

A stack only touches one end of the array, but a queue touches **both** ends. Removing from the front of an array normally means shifting everything left, which is O(n). The fix is to **not shift at all**: let the front index move forward, and when an index reaches the end of the array, **wrap it around to 0** with `% CAPACITY`. That's a **circular queue** (also called a ring buffer).

```
logical queue (front → back):  3  4  5  6  7

physical array:   [6][7][3][4][5]
                         ↑ head = 2
read order: index 2, 3, 4, then wrap to 0, 1
```

**Used in:** BFS (Number of Islands, Rotting Oranges, Course Schedule), level-order traversal of a tree, sliding-window maximum (with a deque), task schedulers, and network/IO buffers. LeetCode 622 *Design Circular Queue* asks for exactly this.

---

## Design Interface

```cpp
class CircularQueue {
public:
    bool enqueue(int x);    // add x at the back
    int  dequeue();         // remove and return the front element
    int  front() const;     // look at the front element
    int  back() const;      // look at the back element
    bool empty() const;
    bool full() const;
    int  size() const;
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `enqueue(x)` | `true` if added | queue is full | returns `false` |
| `dequeue()` | front value | queue is empty | throws `out_of_range` |
| `front()`, `back()` | value | queue is empty | throws `out_of_range` |
| `empty()`, `full()`, `size()` | bool / int | none | always safe |

---

## Approach

Getting to the circular version takes three tries. Each one fixes the problem with the one before.

### Attempt 1: shift on dequeue ❌ O(n)

Keep the front at index 0, like the static array: enqueue = `pushBack`, dequeue = `removeAt(0)`.

```
dequeue on [1][2][3][4]  →  shift everything left  →  [2][3][4]
```

It's correct, but every dequeue shifts all n elements, so dequeue is **O(n)**. BFS calls dequeue for every node, so it gets slow.

### Attempt 2: moving front and rear, no wrap ❌ fills up early

Don't shift. Keep `frontIdx` and `rearIdx`, and just move `frontIdx` forward on dequeue. Both operations are now O(1), but the indices only ever move **right**:

```
CAPACITY 5. enqueue 1..5, then dequeue twice:

[ ][ ][3][4][5]
       ↑front  ↑rear is at the last slot → enqueue says "full"
```

Slots 0 and 1 are free, but the queue can't use them. After enough enqueues and dequeues, it reports "full" with almost nothing in it.

### Attempt 3: wrap around ✅ circular

When an index would go past the end, send it back to the start: `next = (i + 1) % CAPACITY`. Now the free slots at the front get reused.

#### Choose the state

| Field | Meaning |
|-------|---------|
| `int arr[CAPACITY]` | the fixed block |
| `int head` | index of the **front** element |
| `int count` | how many elements are stored |

The back isn't stored. It's worked out from the other two:

- **Next free slot (where to enqueue):** `(head + count) % CAPACITY`
- **Back element:** `(head + count - 1) % CAPACITY`

**Invariant:** `0 ≤ count ≤ CAPACITY`, and the queue in order is `arr[head]`, `arr[(head+1) % CAPACITY]`, … for `count` elements.

> **Why store `count` instead of a `tail` index?** With only `head` and `tail`, an **empty** queue and a **full** queue both end up with `head == tail`, and you can't tell them apart. Storing `count` removes that ambiguity: empty is `count == 0`, full is `count == CAPACITY`.
>
> The other standard fix is to **keep one slot always unused**. Then "full" is `(tail + 1) % CAPACITY == head`. It works, but it wastes a slot and is easier to get wrong.

#### `enqueue(x)`

1. If `full()`, return `false`.
2. `tail = (head + count) % CAPACITY`
3. `arr[tail] = x`, then `count++`.

#### `dequeue()`

1. If `empty()`, throw.
2. `x = arr[head]`
3. `head = (head + 1) % CAPACITY`, which moves the front forward and wraps if needed.
4. `count--`, then return `x`.

#### `front()` / `back()`

- `front`: `arr[head]`
- `back`: `arr[(head + count - 1) % CAPACITY]`

Both throw if the queue is empty.

#### Full trace (CAPACITY = 5)

| Step | Array | head | count | Note |
|------|-------|------|-------|------|
| enqueue 1..5 | `[1][2][3][4][5]` | 0 | 5 | full |
| enqueue 6 | `[1][2][3][4][5]` | 0 | 5 | returns `false` |
| dequeue → 1 | `[ ][2][3][4][5]` | 1 | 4 | |
| dequeue → 2 | `[ ][ ][3][4][5]` | 2 | 3 | |
| enqueue 6 | `[6][ ][3][4][5]` | 2 | 4 | tail = (2+3) % 5 = **0**, so it wraps |
| enqueue 7 | `[6][7][3][4][5]` | 2 | 5 | tail = (2+4) % 5 = 1 |
| front / back | | | | `arr[2]` = 3, `arr[(2+5-1) % 5]` = `arr[1]` = 7 |
| dequeue all | | | | 3, 4, 5, then head wraps to 0: 6, 7 |

### Edge cases to test

- `dequeue` / `front` / `back` on an empty queue.
- Fill it completely, then check that `enqueue` returns `false`.
- **Wrap-around:** fill, dequeue a few, then enqueue again. The new items must land at index 0, 1, …
- Empty it out after wrapping, then refill. `head` can be anywhere and it must still work.

---

## Final Code

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

class CircularQueue {
private:
    static constexpr int CAPACITY = 5;
    int arr[CAPACITY];
    int head = 0;                       // index of the front element
    int count = 0;                      // number of elements stored

public:
    bool empty() const { return count == 0; }
    bool full() const  { return count == CAPACITY; }
    int size() const   { return count; }

    // O(1): the next free slot is `count` steps after head, wrapped
    bool enqueue(int x) {
        if (full()) return false;
        int tail = (head + count) % CAPACITY;
        arr[tail] = x;
        count++;
        return true;
    }

    // O(1): read the front, then move head forward (wrapping)
    int dequeue() {
        if (empty()) throw out_of_range("dequeue from empty queue");
        int x = arr[head];
        head = (head + 1) % CAPACITY;
        count--;
        return x;
    }

    // O(1)
    int front() const {
        if (empty()) throw out_of_range("front of empty queue");
        return arr[head];
    }

    // O(1)
    int back() const {
        if (empty()) throw out_of_range("back of empty queue");
        return arr[(head + count - 1) % CAPACITY];
    }
};

int main() {
    CircularQueue q;
    for (int i = 1; i <= 5; i++) q.enqueue(i);    // [1][2][3][4][5]   head 0
    cout << q.enqueue(6) << '\n';                 // 0  (full)

    cout << q.dequeue() << '\n';                  // 1
    cout << q.dequeue() << '\n';                  // 2   → [ ][ ][3][4][5]   head 2

    q.enqueue(6);                                 // wraps to index 0
    q.enqueue(7);                                 // index 1 → [6][7][3][4][5]
    cout << q.front() << ' ' << q.back() << '\n'; // 3 7
    cout << q.size() << '\n';                     // 5

    while (!q.empty()) cout << q.dequeue() << ' ';   // 3 4 5 6 7
    cout << '\n';

    try { q.dequeue(); }
    catch (const out_of_range& e) { cout << "error: " << e.what() << '\n'; }   // error: dequeue from empty queue
}
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| `enqueue`, `dequeue`, `front`, `back`, `empty`, `full`, `size` | O(1) | O(CAPACITY) total |

| Approach | enqueue | dequeue | Problem |
|----------|---------|---------|---------|
| Shift on dequeue | O(1) | **O(n)** | slow |
| Moving indices, no wrap | O(1) | O(1) | reports full while slots are free |
| **Circular** | **O(1)** | **O(1)** | none ✅ |

## Key Takeaways

- **Never shift on dequeue.** Move `head` forward instead.
- **`% CAPACITY` makes the array a ring.** The next index is `(i + 1) % CAPACITY`, and the k-th element after head is at `(head + k) % CAPACITY`.
- **Store `count`** so that empty (`count == 0`) and full (`count == CAPACITY`) can't be confused.
- **In real C++ code** use `std::queue<int>` (`push`, `front`, `pop`) for BFS, or `std::deque<int>` when you need both ends.
- **Follow-up:** a **circular deque** (LeetCode 641) adds `pushFront` and `popBack`. Moving head backwards is `head = (head - 1 + CAPACITY) % CAPACITY`. The `+ CAPACITY` keeps it from going negative, because `%` of a negative number is negative in C++.

**Previous:** [Stack using Array](stack_using_array.md) · **Next:** [Queue using Stacks](queue_using_stacks.md)
