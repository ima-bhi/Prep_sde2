# Two Sum

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 1](https://leetcode.com/problems/two-sum/) | Easy | Array & Hashing | Solved on my own ✅ |

## Problem

Given an integer array `nums` and an integer `target`, return the **indices** of the two numbers that add up to `target`. Exactly one solution exists, and you can't use the same element twice. The answer can be in any order.

## Quick Revision

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | One-pass Hash Map | For each `nums[i]`, look up its complement `target - nums[i]` among the values seen so far; if it isn't there, store `nums[i] → i`. | O(n) | O(n) |
| Alternative | Brute Force | Try every pair `(i, j)` with `i < j`. | O(n²) | O(1) |
| Alternative | Sort + Two Pointers | Sort `(value, index)` pairs, then move `l` / `r` inward based on the sum. | O(n log n) | O(n) |
| Best | Same as Mine | One pass, one hash lookup per element. Every element must be read at least once, so O(n) is the minimum. | O(n) | O(n) |

---

## My Approach: One-pass Hash Map

> For each `nums[i]`, look up its complement `target - nums[i]` among the values seen so far; if it isn't there, store `nums[i] → i`.

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;
        mp.insert({nums[0], 0});
        // need 2 el to match target
        for (int i = 1; i < nums.size(); i++) {
            // find key in map
            int key = target - nums[i];
            if (mp.find(key) != mp.end()) {
                // key find
                return {i, mp[key]};
            }
            mp[nums[i]] = i;
        }
        return {};
    }
```

- **Time:** O(n) on average. Each element gets one `find` and at most one insert.
- **Space:** O(n) for the map.

## Review Notes

- ✅ Correct, and it's the optimal approach.
- ✅ **Check first, then insert.** This is the important detail. Because `nums[i]` goes into the map only *after* its complement is checked, an element can never pair with itself. For example, `[3, 2, 4]` with target 6 doesn't return `[0, 0]`.
- ✅ Handles duplicates. For `[3, 3]` with target 6, at `i = 1` the key is 3, which is already in the map at index 0, so it returns `{1, 0}`.
- ✅ Returning `{i, mp[key]}` (larger index first) is fine, because LeetCode accepts any order.
- ✂️ **Inserting `nums[0]` before the loop isn't needed.** Start the loop at `i = 0` with an empty map. The first lookup simply misses, and `nums[0]` is inserted inside the loop. Your version also reads `nums[0]` without checking the size, which only works because LeetCode guarantees at least 2 elements.
- ✂️ **`mp[key]` searches the map a second time** after `find` already found it. Keep the iterator: `auto it = mp.find(key);`, then return `it->second`. It's the same idea as Contains Duplicate's `insert().second`: one lookup instead of two.
- ⚠️ **`i < nums.size()`** compares a signed `int` with an unsigned `size_t`, which gives a compiler warning. Use `i < (int)nums.size()`.
- ✂️ **`return {};`** can never run, because a solution is guaranteed. Keeping it is fine, since the function must still return something on every path.

**Cleaned-up version of my code:**

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;                      // value -> index
    for (int i = 0; i < (int)nums.size(); i++) {
        auto it = seen.find(target - nums[i]);         // one lookup
        if (it != seen.end()) return {it->second, i};
        seen[nums[i]] = i;                             // insert after checking
    }
    return {};
}
```

---

## Alternative Approach: Brute Force

> Try every pair `(i, j)` with `i < j`.

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    int n = nums.size();
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)       // j starts at i + 1: no element used twice
            if (nums[i] + nums[j] == target) return {i, j};
    return {};
}
```

- **Time:** O(n²)
- **Space:** O(1)
- **When to mention it:** as the starting point in an interview. Say it, give its complexity, then improve it with the hash map. It's also the right choice if memory is very tight.

---

## Alternative Approach: Sort + Two Pointers

> Sort `(value, index)` pairs, then move `l` / `r` inward based on the sum.

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    int n = nums.size();
    vector<pair<int, int>> v(n);                  // {value, original index}
    for (int i = 0; i < n; i++) v[i] = {nums[i], i};
    sort(v.begin(), v.end());

    int l = 0, r = n - 1;
    while (l < r) {
        int sum = v[l].first + v[r].first;
        if (sum == target) return {v[l].second, v[r].second};
        if (sum < target) l++;                    // need a bigger sum
        else r--;                                 // need a smaller sum
    }
    return {};
}
```

- **Time:** O(n log n), from the sort
- **Space:** O(n) for the pairs
- **Why it's not better:** sorting loses the original positions, so you have to carry the indices along in pairs. That makes it slower than the hash map and no smaller.
- **Where it wins:** if the array is **already sorted**, two pointers needs **O(1)** space and no hash map. That's [Two Sum II (LeetCode 167)](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/), and the same idea drives 3Sum.

---

## Best Approach (Optimized): Same as Mine

> One pass, one hash lookup per element.

The cleaned-up version above is the answer to give in an interview. No approach beats O(n) time, because every element has to be read at least once, and the hash map makes each "have I seen the complement?" check O(1) on average.

- **Time:** O(n) on average
- **Space:** O(n)
- **Why best:** a single pass, and it stops as soon as the pair is found.

---

## Key Takeaways

- **Turn "find a pair" into "have I seen the complement?"** For each `x`, look up `target - x`. A hash map makes that lookup O(1).
- **Store `value → index`** when the problem asks for indices. If it only asked whether a pair exists, an `unordered_set` would be enough.
- **Check before you insert**, so an element never pairs with itself, and duplicates like `[3, 3]` still work.
- **Use the iterator from `find`** (`it->second`) instead of looking the key up again with `mp[key]`.
- **Sorted input? Use two pointers instead.** That's O(1) space (Two Sum II, 3Sum).
