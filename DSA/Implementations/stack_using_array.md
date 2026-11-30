# Stack using Array

| Type | Language | Difficulty | Builds on |
|------|----------|------------|-----------|
| Data structure from scratch | C++ | Easy | [Static Array](static_array.md) |

## Summary

A **stack** is **LIFO: last in, first out**. Think of a pile of plates: you add to the top and take from the top. You never touch the middle.

The end of an array is the one place where adding and removing cost O(1), because nothing has to shift. So a stack is just a static array where **the end of the array is the top of the stack**, and you only ever use the end.

```
push 1, 2, 3            pop → 3

 [3]  ← top              
 [2]                      [2]  ← top
 [1]                      [1]

array: [1][2][3][ ][ ]    array: [1][2][ ][ ][ ]
topIdx = 2                topIdx = 1
```

**Used in:** Valid Parentheses, Min Stack, Daily Temperatures (monotonic stack), Evaluate Reverse Polish Notation, undo/redo, and DFS without recursion. The call stack in every program works this way too.

---

## Design Interface

```cpp
class ArrayStack {
public:
    bool push(int x);       // add x on top
    int  pop();             // remove and return the top element
    int  peek() const;      // return the top element without removing it
    bool empty() const;
    bool full() const;
    int  size() const;
};
```

| Method | Returns | Invalid case | Behaviour on invalid |
|--------|---------|--------------|----------------------|
| `push(x)` | `true` if added | stack is full (**overflow**) | returns `false` |
| `pop()` | top value | stack is empty (**underflow**) | throws `out_of_range` |
| `peek()` | top value | stack is empty | throws `out_of_range` |
| `empty()`, `full()`, `size()` | bool / int | none | always safe |

> `std::stack` splits "look" and "remove" into `top()` and `pop()`, and its `pop()` returns `void`. Here `pop()` returns the value, which is what most "implement a stack" questions expect. Say which version you're writing.

---

## Approach

### 1. Choose the state

| Field | Meaning |
|-------|---------|
| `int arr[CAPACITY]` | the fixed block |
| `int topIdx` | **index of the top element**; `-1` means empty |

**Invariant:** `-1 ≤ topIdx ≤ CAPACITY - 1`, the elements are `arr[0 … topIdx]`, and `arr[topIdx]` is the top.

> **Why `-1` and not `0`?** `topIdx` points *at* the top element. With zero elements there's no top, so it sits one before index 0. Then `size() = topIdx + 1`, `empty()` is `topIdx == -1`, and `full()` is `topIdx == CAPACITY - 1`.
>
> The other common convention stores `count` (the next free slot) and starts it at `0`, just like `length` in the static array. Both work. Pick one and don't mix them.

### 2. `push(x)`: move up, then write

1. If `full()`, return `false` (overflow).
2. `topIdx++`, so it now points at the next free slot.
3. `arr[topIdx] = x`.

Written together: `arr[++topIdx] = x`. **Pre**-increment, because the index must move before the write.

### 3. `pop()`: read, then move down

1. If `empty()`, throw (underflow).
2. Read `arr[topIdx]`.
3. `topIdx--`.

Written together: `return arr[topIdx--]`. **Post**-decrement, because the read must happen before the index moves.

> ⚠️ **The classic bug:** swapping them. `arr[topIdx++] = x` overwrites the current top. `arr[--topIdx]` returns the element *below* the top.

### 4. `peek()`

If empty, throw. Otherwise return `arr[topIdx]` and don't change anything.

### Edge cases to test

- `pop` / `peek` on a new (empty) stack.
- Push until full: the last push returns `false`, and the top is unchanged.
- Push → pop → push: the slot gets reused.
- Pop everything: `empty()` is `true` again and `topIdx` is back to `-1`.

---

## Final Code

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

class ArrayStack {
private:
    static constexpr int CAPACITY = 5;
    int arr[CAPACITY];
    int topIdx = -1;                    // index of the top element; -1 = empty

public:
    bool empty() const { return topIdx == -1; }
    bool full() const  { return topIdx == CAPACITY - 1; }
    int size() const   { return topIdx + 1; }

    // O(1)
    bool push(int x) {
        if (full()) return false;       // overflow
        arr[++topIdx] = x;              // move up, then write
        return true;
    }

    // O(1)
    int pop() {
        if (empty()) throw out_of_range("pop from empty stack");   // underflow
        return arr[topIdx--];           // read, then move down
    }

    // O(1)
    int peek() const {
        if (empty()) throw out_of_range("peek on empty stack");
        return arr[topIdx];
    }
};

int main() {
    ArrayStack st;
    st.push(1); st.push(2); st.push(3);
    cout << st.peek() << '\n';   // 3
    cout << st.pop() << '\n';    // 3
    cout << st.pop() << '\n';    // 2
    cout << st.size() << '\n';   // 1

    for (int i = 0; i < 6; i++)
        if (!st.push(i)) cout << "overflow at " << i << '\n';   // 1 + 4 pushes fill it: overflow at 4, 5

    while (!st.empty()) cout << st.pop() << ' ';   // 3 2 1 0 1
    cout << '\n';

    try { st.pop(); }
    catch (const out_of_range& e) { cout << "error: " << e.what() << '\n'; }   // error: pop from empty stack
}
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| `push`, `pop`, `peek`, `empty`, `full`, `size` | O(1) | O(CAPACITY) total |

## Key Takeaways

- **A stack is an array that only uses its end.** That's why every operation is O(1).
- **`arr[++topIdx] = x` to push, `arr[topIdx--]` to pop.** Move, then write. Read, then move.
- **Overflow** means pushing onto a full stack. **Underflow** means popping an empty one. Handle both.
- **In real C++ code**, a `vector<int>` already is a stack: `push_back`, `back`, `pop_back`. It also grows, so it never overflows.
- **Follow-up:** *two stacks in one array.* Stack A grows from the left (`topA` starts at `-1`) and stack B grows from the right (`topB` starts at `CAPACITY`). The array is full when `topA + 1 == topB`. Neither stack wastes space the other could use.

**Previous:** [Dynamic Array](dynamic_array.md) · **Next:** [Queue using Array](queue_using_array.md)
