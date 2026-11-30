# Group Anagrams

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 49](https://leetcode.com/problems/group-anagrams/) | Medium | Array & Hashing | Solved on my own ✅ |

## Problem

Given an array of strings `strs`, group the **anagrams** together and return the groups in any order. Two strings are anagrams if they use exactly the same letters the same number of times, like `"eat"`, `"tea"` and `"ate"`. All strings are lowercase English letters.

## Quick Revision

`n` = number of strings, `k` = length of the longest string.

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | Sort by Sorted Form + Group Neighbours | Sort the list with a comparator that compares each string's sorted letters, so anagrams end up next to each other; then cut into groups where the sorted form changes. | O(n log n · k log k) | O(n·k) |
| Better | Hash Map: Sorted String → Group | Anagrams have the same sorted string, so use it as a map key and push each word into its group. | O(n · k log k) | O(n·k) |
| Best | Hash Map: Letter Count → Group | Use the 26 letter counts as the key instead of sorting, so building a key is O(k). | O(n·k) | O(n·k) |

---

## My Approach: Sort by Sorted Form + Group Neighbours

> Sort the list with a comparator that compares each string's sorted letters, so anagrams end up next to each other; then cut into groups where the sorted form changes.

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
        //sort using lambda approach
        sort(strs.begin(), strs.end(), [](string a, string b) {
            sort(a.begin(), a.end());
            sort(b.begin(), b.end());
            return a < b;
        });

        vector<vector<string>> ss;
        vector<string> sm;
        string key = "";

        for (int i = 0; i < strs.size(); i++) {
            if (i == 0) {
                string sKey = strs[i];
                sort(sKey.begin(), sKey.end());
                key = sKey;
                sm.push_back(strs[i]);
            } else {
                string sKey = strs[i];
                sort(sKey.begin(), sKey.end());

                if (key == sKey) {
                    sm.push_back(strs[i]);
                } else {
                    // different string
                    key = sKey;
                    ss.push_back(sm);
                    sm = {};
                    sm.push_back(strs[i]);
                }
            }
        }

        if (!sm.empty()) {
            ss.push_back(sm);
        }

        return ss;
    }
```

- **Time:** O(n log n · k log k). `sort` makes about n log n comparisons, and **each comparison copies and sorts two strings**, which is O(k log k). The grouping loop adds O(n · k log k).
- **Space:** O(n·k) for the output, plus O(k) for the two copies in each comparison.

## Review Notes

- ✅ Correct. Comparing sorted forms puts anagrams next to each other, and the loop starts a new group whenever the sorted form changes.
- ✅ The comparator is valid for `sort`. It uses `<` on the sorted strings, so it's a proper "strictly less than" ordering, not `<=`.
- ✅ Taking `string a, string b` **by value** is required here, because the lambda sorts them. With `const string&`, the code wouldn't compile. A plain `string&` would modify the very words being sorted, and a comparator isn't allowed to change its arguments.
- ⚠️ **The comparator re-sorts both strings on every comparison.** One word takes part in about log n comparisons, so its letters are sorted about 2 log n times. Compute each sorted key **once**, store it next to the word, and sort those pairs. See the cleaned-up version below.
- ✂️ **The `i == 0` branch repeats the `else` branch.** Compute `sKey` once at the top of the loop, and start a new group when `i == 0 || sKey != key`.
- ✂️ `ss.push_back(sm)` **copies** the whole group, then `sm = {}` throws the original away. `ss.push_back(move(sm))` moves it instead. Even simpler, push an empty group into the result and add to `res.back()` directly, so no temporary `sm` is needed.
- ⚠️ `i < strs.size()` compares signed with unsigned. Use `(int)strs.size()`.
- ℹ️ It **reorders the input** `strs`. LeetCode allows that, but in an interview, say so or work on a copy.

**Cleaned-up version of my code** (same idea, each key sorted once):

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    // 1. Build each word's key ONCE: {sorted letters, original word}
    vector<pair<string, string>> items;
    items.reserve(strs.size());
    for (const string& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        items.push_back({key, s});
    }

    // 2. Sort by key (pairs compare .first first), so anagrams sit together
    sort(items.begin(), items.end());

    // 3. Start a new group wherever the key changes
    vector<vector<string>> res;
    for (int i = 0; i < (int)items.size(); i++) {
        if (i == 0 || items[i].first != items[i - 1].first) res.push_back({});
        res.back().push_back(items[i].second);
    }
    return res;
}
```

- **Time:** O(n · k log k) to build the keys, plus O(n log n · k) to sort the pairs, because comparing two strings is O(k).
- **Space:** O(n·k)

---

## Better Approach: Hash Map: Sorted String → Group

> Anagrams have the same sorted string, so use it as a map key and push each word into its group.

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;     // sorted letters -> words
    for (const string& s : strs) {
        string key = s;
        sort(key.begin(), key.end());                 // "tea" -> "aet"
        groups[key].push_back(s);                     // [] creates the group if it's new
    }

    vector<vector<string>> res;
    res.reserve(groups.size());
    for (auto& [key, words] : groups) res.push_back(move(words));
    return res;
}
```

- **Time:** O(n · k log k). Each word is sorted once, and each map operation is O(k) on average to hash the key.
- **Space:** O(n·k)
- **Why better:** no sorting of the whole list. The hash map does the grouping in one pass, so the `n log n` factor disappears, and the code is half the length.

---

## Best Approach (Optimized): Hash Map: Letter Count → Group

> Use the 26 letter counts as the key instead of sorting, so building a key is O(k).

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;     // letter counts -> words
    for (const string& s : strs) {
        string key(26, 0);                            // 26 counters stored as chars
        for (char c : s) key[c - 'a']++;              // "tea" and "eat" give the same key
        groups[key].push_back(s);
    }

    vector<vector<string>> res;
    res.reserve(groups.size());
    for (auto& [key, words] : groups) res.push_back(move(words));
    return res;
}
```

- **Time:** O(n·k). Building a key is O(k + 26), with no sorting.
- **Space:** O(n·k)
- **Why best:** it replaces the O(k log k) sort per word with an O(k) count. This is the answer to give in an interview, and it's the same counting idea as Valid Anagram's `int count[26]`.

> **Why the key is a `string(26, 0)`:** `unordered_map` can't use `array<int, 26>` as a key without a custom hash, but `string` hashes out of the box. Each of the 26 chars holds one letter's count. That's safe here because LeetCode limits words to 100 letters and a `char` holds up to 127. For longer strings, build a key like `"1#0#0#…"` with `to_string(count) + '#'` for each letter.

---

## Key Takeaways

- **Group by a canonical key.** Everything in a group maps to the same key: sorted letters, or letter counts. Then `unordered_map<key, vector<...>>` does the grouping in one pass.
- **Sorting key: O(k log k). Counting key: O(k).** For a fixed alphabet (26 letters), counting wins.
- **Don't do expensive work inside a sort comparator.** It runs about n log n times. Compute the keys once, then sort or hash them.
- **`groups[key].push_back(s)`** relies on `[]` creating an empty vector for a new key. That's the one place the `m[key]` auto-insert is exactly what you want.
- **Move groups out of the map** (`move(words)`) instead of copying them into the result.
- **Related:** Valid Anagram (same counting idea for one pair), [Two Sum](two_sum.md) (hash map lookup), Find All Anagrams in a String (counting with a sliding window).
