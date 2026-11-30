# Queue using Stacks

| Type | Language | Difficulty | Builds on | Problem |
|------|----------|------------|-----------|---------|
| Data structure from other structures | C++ | Easy | [Stack using Array](stack_using_array.md), [Queue using Array](queue_using_array.md) | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks/) |

## Summary

Build a **FIFO queue** using only **LIFO stacks**, where the only stack operations allowed are push, pop, top, size and empty.

One stack alone gives the wrong order, because the newest element is on top. But **pouring one stack into another reverses it**, and reversing a LIFO order gives FIFO order. So use two stacks:

- **`in`**: every new element is pushed here.
- **`out`**: elements are popped from here. When `out` is empty, pour all of `in` into it. That puts the oldest element on top.

```
push 1, 2, 3                       pop: out is empty, so pour in → out

  in      out                        in      out
 [3]                                         [1]  ← oldest is now on top
 [2]                                         [2]
 [1]                                         [3]
```

The key trick: **only pour when `out` is empty.** Each element is then moved at most once, so every operation is **amortized O(1)**.

**Why it's asked:** it tests whether you understand LIFO vs FIFO and **amortized analysis**. The same idea shows up in functional programming (immutable queues) and in Min Queue / sliding-window problems.

---

## Design Interface

The interface from LeetCode 232:

```cpp
class MyQueue {
public:
    MyQueue();
    void push(int x);       // add x at the back of the queue
    int  pop();             // remove and return the front element
    int  peek();            // return the front element without removing it
    bool empty();           // true if the queue has no elements
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `push(x)` | nothing | none | always works (`std::stack` grows) |
| `pop()` | front value | queue is empty | throws `out_of_range` (LeetCode never calls it on empty) |
| `peek()` | front value | queue is empty | throws `out_of_range` |
| `empty()` | bool | none | always safe |

**Allowed tools:** two `std::stack<int>`, using only `push`, `top`, `pop`, `size` and `empty`. No indexing, and no peeking at the bottom.

---

## Approach

### Attempt 1: pour back and forth every time ❌ O(n) per pop

Keep everything in `in`. For each `pop`, pour all of `in` into `out`, pop the top of `out`, then pour everything back into `in`.

It's correct, but every `pop` / `peek` moves all n elements **twice**, so it's O(n) per operation and O(n²) over n operations.

### Attempt 2: lazy transfer ✅ amortized O(1)

The waste in attempt 1 is pouring back. Once elements are in `out`, they are **already in queue order** (oldest on top), so leave them there.

#### Choose the state

| Field | Meaning |
|-------|---------|
| `stack<int> in` | new elements; **newest on top** |
| `stack<int> out` | elements ready to leave; **oldest on top** |

**Invariant:** the queue in front-to-back order is `out` from top to bottom, followed by `in` from bottom to top. Everything in `out` is older than everything in `in`.

#### Helper: `transferIfNeeded()`

Pour only when `out` is empty.

1. If `out` is **not** empty, do nothing. Its top is already the front of the queue.
2. Otherwise, while `in` isn't empty: `out.push(in.top()); in.pop();`

> ⚠️ **Never pour while `out` still has elements.** That would put newer elements on top of older ones and break FIFO order. That's the invariant above.

#### `push(x)`

`in.push(x)`. Always O(1).

#### `peek()`

1. If `empty()`, throw.
2. `transferIfNeeded()`.
3. Return `out.top()`.

#### `pop()`

1. `x = peek()`, which also does the transfer.
2. `out.pop()`, then return `x`.

#### `empty()`

`in.empty() && out.empty()`. The queue's elements can be split across both stacks.

#### Full trace

| Step | `in` (bottom → top) | `out` (bottom → top) | Result |
|------|---------------------|----------------------|--------|
| push 1 | 1 | – | |
| push 2 | 1 2 | – | |
| peek | – | 2 1 | `out` was empty → pour → **1** |
| pop | – | 2 | **1** |
| push 3 | 3 | 2 | goes to `in`; `out` is untouched |
| pop | 3 | – | `out` not empty → no pour → **2** |
| pop | – | – | `out` empty → pour 3 → **3** |
| empty | – | – | **true** |

### Why it's amortized O(1)

Follow one element through its whole life. It is:

1. pushed onto `in` **once**
2. popped from `in` **once** (during a transfer)
3. pushed onto `out` **once**
4. popped from `out` **once**

That's 4 stack operations per element, **no matter how the calls are mixed**. Over n operations the total work is at most 4n, which is O(1) per operation on average.

A single `pop` can still be O(n), when it triggers a transfer of n elements. But that only happens after n cheap pushes paid for it. This is the same reasoning as `vector::push_back` doubling.

### Edge cases to test

- `pop` / `peek` on an empty queue.
- Interleaved operations: push, pop, push, push, pop… Order must stay FIFO.
- Push after a transfer while `out` still has elements. The new item must wait behind them.
- `empty()` when elements are only in `in`, or only in `out`.

---

## Final Code

```cpp
#include <iostream>
#include <stack>
#include <stdexcept>
using namespace std;

class MyQueue {
private:
    stack<int> in;      // newest on top
    stack<int> out;     // oldest on top

    // Pour in → out only when out is empty, so FIFO order is kept
    void transferIfNeeded() {
        if (!out.empty()) return;
        while (!in.empty()) {
            out.push(in.top());
            in.pop();
        }
    }

public:
    MyQueue() {}

    // O(1)
    void push(int x) {
        in.push(x);
    }

    // amortized O(1)
    int peek() {
        if (empty()) throw out_of_range("peek on empty queue");
        transferIfNeeded();
        return out.top();
    }

    // amortized O(1)
    int pop() {
        int x = peek();     // peek also transfers if needed
        out.pop();
        return x;
    }

    // O(1)
    bool empty() {
        return in.empty() && out.empty();
    }
};

int main() {
    MyQueue q;
    q.push(1);
    q.push(2);
    cout << q.peek() << '\n';    // 1
    cout << q.pop() << '\n';     // 1
    q.push(3);
    cout << q.pop() << '\n';     // 2
    cout << q.pop() << '\n';     // 3
    cout << boolalpha << q.empty() << '\n';   // true

    for (int i = 10; i <= 50; i += 10) q.push(i);
    while (!q.empty()) cout << q.pop() << ' ';   // 10 20 30 40 50
    cout << '\n';
}
```

> **With your own stack:** swap `stack<int>` for the `ArrayStack` from [Stack using Array](stack_using_array.md). Its `peek()` plays the role of `top()`, and its `pop()` already returns the value. The only new case is that `push` can fail when the fixed-size stack is full.

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| `push`, `empty` | O(1) | |
| `pop`, `peek` | **amortized O(1)**; O(n) worst case for a single call | |
| Total | O(n) for any n operations | O(n) |

| Approach | push | pop / peek |
|----------|------|------------|
| Pour back and forth every time | O(1) | O(n) |
| **Lazy transfer (two stacks)** | **O(1)** | **amortized O(1)** ✅ |

## Key Takeaways

- **Two LIFOs make a FIFO.** Pouring one stack into another reverses the order.
- **Only transfer when `out` is empty.** That one rule keeps FIFO order and gives amortized O(1).
- **Amortized ≠ every call.** Explain it by following one element: each one is moved at most once.
- **Reverse problem:** [Stack using Queues](stack_using_queues.md) (LeetCode 225). With one queue, after each push, rotate the older `size - 1` elements to the back so the newest is at the front. Push becomes O(n), and pop/top become O(1).

**Previous:** [Queue using Array](queue_using_array.md) · **Next:** [Stack using Queues](stack_using_queues.md)
