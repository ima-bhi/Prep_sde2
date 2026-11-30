# Concatenation of Array

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 1929](https://leetcode.com/problems/concatenation-of-array/) | Easy | Array | Solved on my own ✅ |

## Problem

Given an integer array `nums` of length `n`, return an array `ans` of length `2n` where `ans[i] == nums[i]` and `ans[i + n] == nums[i]`. In other words, `nums` followed by `nums` again.

## Quick Revision

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | Pre-size + Fill Both Halves | Make `ans` size `2n` up front, then one loop writes `nums[i]` into `ans[i]` and `ans[n + i]`. | O(n) | O(n) output, O(1) extra |
| Alternative | Copy + Insert (STL) | Copy `nums` into `ans`, then append `nums` again with `insert`. Shorter, but can allocate twice. | O(n) | O(n) output, O(1) extra |
| Best | Same as Mine | You must write 2n values, so O(n) time and O(n) output is the minimum. Mine does it with one allocation and one pass. | O(n) | O(n) output, O(1) extra |

---

## My Approach: Pre-size + Fill Both Halves

> Make `ans` size `2n` up front, then one loop writes `nums[i]` into `ans[i]` and `ans[n + i]`.

```cpp
vector<int> getConcatenation(vector<int>& nums) {
    int n=nums.size();
    vector<int>ans(2*n);
    for(int i=0;i<n;i++){
        ans[i]=ans[n+i]=nums[i];
    }
    return ans;
}
```

- **Time:** O(n), a single pass
- **Space:** O(n) for the output, O(1) extra

## Review Notes

- ✅ Correct, and already optimal.
- ✅ `vector<int> ans(2*n)` creates all 2n elements, so writing `ans[i] = ...` is safe. With `reserve(2*n)` instead, the same writes would be undefined behaviour, because `reserve` only sets capacity and creates no elements.
- ✅ `ans[i] = ans[n+i] = nums[i]` is a valid chained assignment. It runs right to left, so both slots get `nums[i]`.
- ✅ `return ans;` doesn't copy. The compiler moves the vector or builds it in place (RVO).
- ✂️ Only spacing to tidy. The logic doesn't need to change.

**Cleaned-up version of my code:**

```cpp
vector<int> getConcatenation(vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(2 * n);
    for (int i = 0; i < n; i++) {
        ans[i] = ans[n + i] = nums[i];
    }
    return ans;
}
```

---

## Alternative Approach: Copy + Insert (STL)

> Copy `nums` into `ans`, then append `nums` again with `insert`.

```cpp
vector<int> getConcatenation(vector<int>& nums) {
    vector<int> ans = nums;                           // copy: first half
    ans.insert(ans.end(), nums.begin(), nums.end());  // append: second half
    return ans;
}
```

- **Time:** O(n)
- **Space:** O(n) for the output, O(1) extra
- **Compared with mine:** shorter and has no index arithmetic, but it's not faster. `ans` starts with capacity `n`, so the `insert` usually reallocates and copies the first half a second time. Add `ans.reserve(2 * nums.size())` before the insert if you use this version.
- ⚠️ **Trap:** `nums.insert(nums.end(), nums.begin(), nums.end())` on the **same** vector is undefined behaviour. The insert can reallocate while it's still reading from `nums`, so the source iterators point at freed memory. Here `ans` and `nums` are different vectors, so it's safe.

---

## Best Approach (Optimized): Same as Mine

> You must write 2n values, so O(n) time and O(n) output is the minimum.

No approach beats O(n) time, because every one of the 2n output slots has to be written. My approach makes one allocation of exactly the right size and does a single pass with no reallocation, so it's already the answer to give in an interview.

- **Time:** O(n)
- **Space:** O(n) for the output, O(1) extra
- **Why best:** one allocation, one pass, no reallocation.

---

## Key Takeaways

- **Know the output size? Create the vector at that size first** (`vector<int> ans(size)`), then write by index.
- **`reserve` vs `resize`:** after `reserve`, use `push_back`. After `resize` (or the `vector<int> v(n)` constructor), use `v[i] = x`.
- **Never `insert` a vector's own range into itself.** Reallocation invalidates the iterators it's reading from.
- When there is a lower bound you can't beat (here you must write 2n values), say so in the interview instead of hunting for a faster solution.
