# Stack using Queues

| Type | Language | Difficulty | Builds on | Problem |
|------|----------|------------|-----------|---------|
| Data structure from other structures | C++ | Easy | [Queue using Array](queue_using_array.md), [Queue using Stacks](queue_using_stacks.md) | [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues/) |

## Summary

Build a **LIFO stack** using only **FIFO queues**, where the only queue operations allowed are push to back, look at front, pop from front, size and empty.

The problem: a queue hands out the **oldest** element first, but a stack must hand out the **newest**. The fix is to **rotate**. After pushing a new element to the back, take every *older* element off the front and push it to the back again. The new element is then at the front, so a plain `front()` / `pop()` gives LIFO order.

```
push 3 onto a stack holding 2 (top), 1:

queue (front → back):   [2][1]          ← newest already at the front
push 3 to the back:     [2][1][3]
rotate 2 (move front to back twice):
                        [1][3][2]
                        [3][2][1]       ← 3 is at the front = top of the stack
```

**This is the mirror of [Queue using Stacks](queue_using_stacks.md), but it isn't symmetric.** There, pouring one stack into another *reverses* the order, so each element moves only once and you get amortized O(1). Moving elements between queues *keeps* their order, so nothing is reversed for free. Each push has to rotate, so **push is O(n) every time**, not just amortized.

---

## Design Interface

The interface from LeetCode 225:

```cpp
class MyStack {
public:
    MyStack();
    void push(int x);       // push x on top of the stack
    int  pop();             // remove and return the top element
    int  top();             // return the top element without removing it
    bool empty();           // true if the stack has no elements
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `push(x)` | nothing | none | always works (`std::queue` grows) |
| `pop()` | top value | stack is empty | throws `out_of_range` (LeetCode never calls it on empty) |
| `top()` | top value | stack is empty | throws `out_of_range` |
| `empty()` | bool | none | always safe |

**Allowed tools:** `std::queue<int>` with only `push`, `front`, `pop`, `size` and `empty`. No `back()`, which would make `top()` trivial and break the spirit of the problem.

---

## Approach

There are three standard versions. All of them make one of push or pop O(n). The trade-off is which one, and how many queues you need.

### Version A: two queues, costly pop

Keep elements in `q1` in normal queue order, so the newest is at the **back**.

- **push(x):** `q1.push(x)`, O(1).
- **pop():** move the first `size - 1` elements from `q1` to `q2`. The one left in `q1` is the newest, so pop it and return it. Then `swap(q1, q2)`. O(n).

Every `pop` **and** every `top` is O(n), and `top` can't be cheap without also tracking the last pushed value.

### Version B: two queues, costly push

Keep `q1` in **stack order**, so the newest is at the **front**.

- **push(x):** push x into the empty `q2`, move everything from `q1` behind it, then `swap(q1, q2)`. O(n).
- **pop() / top():** `q1.front()`, O(1).

### Version C: one queue, rotate on push ✅ (final code)

Same idea as B, but without a second queue. Rotate the queue in place.

#### Choose the state

| Field | Meaning |
|-------|---------|
| `queue<int> q` | all elements, kept in **stack order**: the front is the top |

**Invariant:** after every method, `q.front()` is the most recently pushed element still in the stack, and the queue from front to back is the stack from top to bottom.

#### `push(x)`

1. `q.push(x)`. x is at the back, behind `n` older elements.
2. Repeat `n = size - 1` times: `q.push(q.front()); q.pop();` This moves each older element from the front to the back.
3. Now x is at the front and the older elements follow in their old order, so the invariant holds.

> ⚠️ Rotate exactly `size - 1` times, counting the size **after** pushing x. Rotating `size` times moves x to the back again.

#### `pop()`

1. If empty, throw.
2. `x = q.front(); q.pop();` and return x.

#### `top()`

If empty, throw. Otherwise return `q.front()`.

#### `empty()`

`q.empty()`

#### Full trace

| Step | Queue (front → back) | Result |
|------|----------------------|--------|
| push 1 | `1` | 0 rotations |
| push 2 | `1 2` → `2 1` | 1 rotation |
| push 3 | `2 1 3` → `1 3 2` → `3 2 1` | 2 rotations |
| top | `3 2 1` | **3** |
| pop | `2 1` | **3** |
| pop | `1` | **2** |
| push 4 | `1 4` → `4 1` | 1 rotation |
| top | `4 1` | **4** |
| pop, pop | – | **4**, then **1** |
| empty | – | **true** |

### Which version to pick

| Version | Queues | push | pop | top |
|---------|--------|------|-----|-----|
| A: costly pop | 2 | O(1) | O(n) | O(n) |
| B: costly push | 2 | O(n) | O(1) | O(1) |
| **C: one queue, rotate** | **1** | **O(n)** | **O(1)** | **O(1)** |

C is the usual interview answer: one queue, the simplest code, and both reads are O(1). Pick A only if the workload is mostly pushes with few pops.

### Edge cases to test

- `pop` / `top` on an empty stack.
- A single element: push one, `top`, then `pop`. No rotations happen.
- Interleaved operations: push, push, pop, push, top… Order must stay LIFO.
- Pop everything, then push again.

---

## Final Code

```cpp
#include <iostream>
#include <queue>
#include <stdexcept>
using namespace std;

class MyStack {
private:
    queue<int> q;       // front of the queue = top of the stack

public:
    MyStack() {}

    // O(n): push to the back, then rotate the older elements behind it
    void push(int x) {
        q.push(x);
        for (int i = 0; i < (int)q.size() - 1; i++) {
            q.push(q.front());
            q.pop();
        }
    }

    // O(1)
    int pop() {
        if (q.empty()) throw out_of_range("pop from empty stack");
        int x = q.front();
        q.pop();
        return x;
    }

    // O(1)
    int top() {
        if (q.empty()) throw out_of_range("top of empty stack");
        return q.front();
    }

    // O(1)
    bool empty() {
        return q.empty();
    }
};

int main() {
    MyStack st;
    st.push(1);
    st.push(2);
    st.push(3);
    cout << st.top() << '\n';    // 3
    cout << st.pop() << '\n';    // 3
    cout << st.pop() << '\n';    // 2
    st.push(4);
    cout << st.top() << '\n';    // 4
    cout << st.pop() << '\n';    // 4
    cout << st.pop() << '\n';    // 1
    cout << boolalpha << st.empty() << '\n';   // true

    for (int i = 10; i <= 50; i += 10) st.push(i);
    while (!st.empty()) cout << st.pop() << ' ';   // 50 40 30 20 10
    cout << '\n';

    try { st.top(); }
    catch (const out_of_range& e) { cout << "error: " << e.what() << '\n'; }   // error: top of empty stack
}
```

> **Why `(int)q.size() - 1`:** `size()` is unsigned. It can't be 0 here because we just pushed, but casting before subtracting is the safe habit. With an empty queue, `q.size() - 1` would wrap around to a huge number.
>
> **With your own queue:** swap `queue<int>` for the `CircularQueue` from [Queue using Array](queue_using_array.md). Use `enqueue` / `dequeue` / `front`, and note that `enqueue` can fail when the fixed-size queue is full.

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| `push` | **O(n)**, every call, not amortized | |
| `pop`, `top`, `empty` | O(1) | |
| Total | O(n) | O(n) |

## Key Takeaways

- **Rotate after push:** push to the back, then move the `size - 1` older elements behind it. The newest ends up at the front.
- **One of push or pop must be O(n).** A queue preserves order when you move elements, so unlike two stacks, there's no free reversal and no amortized O(1).
- **Compare with Queue using Stacks:** stacks → queue is amortized O(1) because pouring reverses the order. Queues → stack is O(n) per push because moving keeps the order.
- **One queue is enough.** Rotating in place does what a second queue would do.
- **In real C++ code**, just use `std::stack<int>` or a `vector<int>`. This problem is about understanding LIFO vs FIFO, not about performance.

**Previous:** [Queue using Stacks](queue_using_stacks.md)
