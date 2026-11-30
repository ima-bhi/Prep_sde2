# Top K Frequent Elements

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Array & Hashing · Heap | Solved on my own ✅ |

## Problem

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements, in any order. The answer is guaranteed to be unique. **Follow-up:** do better than O(n log n).

## Quick Revision

`n` = length of `nums`, `m` = number of distinct values (`m ≤ n`).

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | Count + Max-Heap of Everything | Count with a hash map, push every `{freq, num}` into a max-heap, then pop the top `k`. | O(n + m log m) | O(m) |
| Better | Count + Min-Heap of Size k | Keep only the `k` most frequent in a min-heap; when it grows past `k`, pop the least frequent. | O(n + m log k) | O(m + k) |
| Best | Count + Bucket Sort | Frequencies are between 1 and n, so put each number in `bucket[freq]` and read the buckets from high to low. | O(n) | O(n) |

> Heap refresher: [Heaps in C++ (priority_queue)](../../notes/heap-priority-queue-cpp.html)

---

## My Approach: Count + Max-Heap of Everything

> Count with a hash map, push every `{freq, num}` into a max-heap, then pop the top `k`.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
        //store freq in maap
        unordered_map<int,int>umap;
        for(int x:nums){
            umap[x]++;
        }
        //use max heap for priority queue -> push el in freq,i format
        priority_queue<pair<int,int>>prioq;
        for(auto it:umap)prioq.push({it.second,it.first});
        //return k el
        vector<int>ans;
        while(k>0){
            ans.push_back(prioq.top().second);//el bind
            prioq.pop();
            k--;
        }
        return ans;
    }
```

- **Time:** O(n) to count, O(m log m) to push m pairs, and O(k log m) to pop k of them. Total O(n + m log m).
- **Space:** O(m) for the map and the heap.

## Review Notes

- ✅ Correct.
- ✅ **Putting frequency first in the pair is the key idea.** `pair` compares `.first` and only then `.second`, so a max-heap of `{freq, num}` keeps the most frequent element on top.
- ✅ `umap[x]++` relies on `[]` creating a 0 for a new key, which is exactly right for counting.
- ✂️ **`for (auto it : umap)` copies every map entry.** Use `for (const auto& [num, f] : umap)`. It's a reference, so there's no copy, and the names make `{f, num}` read clearly.
- ✂️ **`while (k > 0) { …; k--; }` changes the parameter `k`.** A `for (int i = 0; i < k; i++)` loop is clearer and keeps `k` intact. Add `ans.reserve(k)` too.
- ℹ️ **Pushing m items one by one is O(m log m).** Building the heap from a whole vector at once is O(m). That's a small win, shown in the [heap notes](../../notes/heap-priority-queue-cpp.html#heapify).
- ⚠️ **It doesn't meet the follow-up.** In the worst case all values are distinct (m = n), so this is O(n log n), the same as sorting. The heap only pays off if you keep it at size **k**, which is the Better approach.

**Cleaned-up version of my code:**

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    priority_queue<pair<int, int>> pq;                    // max-heap of {freq, num}
    for (const auto& [num, f] : freq) pq.push({f, num});

    vector<int> res;
    res.reserve(k);
    for (int i = 0; i < k; i++) {
        res.push_back(pq.top().second);
        pq.pop();
    }
    return res;
}
```

---

## Better Approach: Count + Min-Heap of Size k

> Keep only the `k` most frequent in a min-heap; when it grows past `k`, pop the least frequent.

The trick that feels backwards at first: **to keep the k largest, use a min-heap.** The top of a min-heap is the *smallest* of the k you're holding, which is exactly the one to throw out when something better arrives.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    // min-heap on frequency: top = LEAST frequent of the k kept so far
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    for (const auto& [num, f] : freq) {
        pq.push({f, num});
        if ((int)pq.size() > k) pq.pop();                 // evict the least frequent
    }

    vector<int> res;
    while (!pq.empty()) {
        res.push_back(pq.top().second);
        pq.pop();
    }
    return res;                                           // any order is accepted
}
```

- **Time:** O(n + m log k). The heap never holds more than k + 1 items, so each push and pop is O(log k).
- **Space:** O(m + k)
- **Why better:** when k is much smaller than m, log k is far smaller than log m, and the heap's memory is O(k), not O(m). This is the **standard "top K" pattern** to remember, because it also works on a stream where you can't store everything.

---

## Best Approach (Optimized): Count + Bucket Sort

> Frequencies are between 1 and n, so put each number in `bucket[freq]` and read the buckets from high to low.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    int n = nums.size();
    vector<vector<int>> bucket(n + 1);                    // bucket[f] = numbers seen exactly f times
    for (const auto& [num, f] : freq) bucket[f].push_back(num);

    vector<int> res;
    for (int f = n; f >= 1; f--) {                        // highest frequency first
        for (int num : bucket[f]) {
            res.push_back(num);
            if ((int)res.size() == k) return res;
        }
    }
    return res;
}
```

- **Time:** O(n). Counting is O(n), filling the buckets is O(m), and scanning n + 1 buckets is O(n).
- **Space:** O(n) for the buckets.
- **Why best:** it meets the follow-up with no `log` factor at all. It works because a frequency can never be more than n, so the "sort by frequency" step becomes indexing into an array.

> **Also worth naming in an interview:** *quickselect* on the distinct values by frequency is O(m) on average, but O(m²) in the worst case, and it's longer to write. Bucket sort is the safer O(n) answer.

---

## Key Takeaways

- **Count first, then select.** Almost every "most frequent" problem starts with `unordered_map<int, int> freq`.
- **Top K largest → min-heap of size k. Top K smallest → max-heap of size k.** The heap's top is always the one to evict. This gives O(n log k).
- **Put the sort key first in the pair:** `{freq, num}`, because `pair` compares `.first` first.
- **Bounded values → bucket sort.** When the key (here, a frequency) can only be 0…n, index an array by it instead of sorting. That's O(n).
- **Related:** Kth Largest Element in an Array, K Closest Points to Origin, Sort Characters by Frequency, and Top K Frequent Words (ties broken alphabetically, so you need a custom comparator).
