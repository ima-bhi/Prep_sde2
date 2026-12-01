# Product of Array Except Self

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 238](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Array & Hashing · Prefix Sums | Solved on my own ✅ (with division) |

## Problem

Given an integer array `nums`, return an array `answer` where `answer[i]` is the product of every element of `nums` **except** `nums[i]`. It must run in **O(n) time without using division**. Every prefix and suffix product fits in a 32-bit int.

**Follow-up:** use O(1) extra space. The output array doesn't count.

## Quick Revision

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | Total Product ÷ Self, with Zero Count | Multiply all non-zero values, count the zeros, then: 2+ zeros → all 0; 1 zero → only that slot gets the product; 0 zeros → `total / nums[i]`. | O(n) | O(1) extra |
| Better | Prefix + Suffix Arrays | `answer[i]` = (product of everything left of i) × (product of everything right of i). Build both as arrays. | O(n) | O(n) extra |
| Best | Prefix in Output + Running Suffix | Same idea, but store the prefix products in the output array, then sweep right-to-left with one `suffix` variable. | O(n) | O(1) extra |

---

## My Approach: Total Product ÷ Self, with Zero Count

> Multiply all non-zero values, count the zeros, then: 2+ zeros → all 0; 1 zero → only that slot gets the product; 0 zeros → `total / nums[i]`.

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
        long long tProduct = 1;
        int zeroCount = 0, idx = -1, n = nums.size();

        for (int i = 0; i < n; i++) {
            if (nums[i] == 0) {
                zeroCount++;
                idx = i;
            } else {
                tProduct *= nums[i];
            }
        }

        vector<int> v(n, 0);

        if (zeroCount > 1) {
            return v;
        } else if (zeroCount == 1) {
            v[idx] = tProduct;
            return v;
        } else {
            for (int i = 0; i < n; i++) {
                v[i] = tProduct / nums[i];
            }
            return v;
        }
    }
```

- **Time:** O(n), two passes
- **Space:** O(1) extra (the output doesn't count)

## Review Notes

- ✅ **Correct, and the zero cases are exactly right.** This is where most division attempts fail:
  - **2+ zeros:** every product includes at least one zero, so the answer is all 0.
  - **1 zero:** every slot except the zero's own includes the zero, so it's 0. The zero's slot is the product of all the others.
  - **0 zeros:** `total / nums[i]` divides exactly, because `total` contains `nums[i]` as a factor. Negative numbers are fine too.
- ✅ Skipping zeros in `tProduct` is the key trick. Multiplying them in would make the total 0, and you'd lose the product you need for the 1-zero case.
- ❌ **It breaks the problem's main rule: no division.** LeetCode doesn't check for it, but in an interview this is the first thing you'd be stopped on. Say the division idea as your first thought, then move to prefix and suffix products.
- ⚠️ **`tProduct` can overflow, even as `long long`, when there are 2+ zeros.** The "fits in 32-bit" guarantee covers prefix and suffix products, not "everything except the zeros". With values up to ±30 and n up to 10⁵, that product can be astronomically large. Signed overflow is undefined behaviour in C++. It passes because the value is never used in that case, but it's still a bug. Returning as soon as the second zero appears reduces the risk, but doesn't remove it. The prefix/suffix approaches never multiply more than the guarantee allows.
- ✂️ `v[idx] = tProduct` silently converts `long long` to `int`. It's safe here because that value is a real answer, which the problem guarantees fits, but the conversion is worth noticing.
- ✂️ The three `return v;` lines can be one return at the end.

**Cleaned-up version of my code** (same idea, still uses division):

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size(), zeroCount = 0, zeroIdx = -1;
    long long product = 1;                               // product of the NON-zero values
    for (int i = 0; i < n; i++) {
        if (nums[i] == 0) {
            if (++zeroCount > 1) return vector<int>(n, 0);   // 2+ zeros: every answer is 0
            zeroIdx = i;
        } else {
            product *= nums[i];
        }
    }

    vector<int> res(n, 0);
    if (zeroCount == 1) res[zeroIdx] = product;         // only the zero's slot is non-zero
    else for (int i = 0; i < n; i++) res[i] = product / nums[i];
    return res;
}
```

---

## Better Approach: Prefix + Suffix Arrays

> `answer[i]` = (product of everything left of i) × (product of everything right of i). Build both as arrays.

```
nums:    [ 1,  2,  3,  4]
pre:     [ 1,  1,  2,  6]     pre[i] = nums[0] × … × nums[i-1]   (nothing on the left → 1)
suf:     [24, 12,  4,  1]     suf[i] = nums[i+1] × … × nums[n-1] (nothing on the right → 1)
answer:  [24, 12,  8,  6]     pre[i] × suf[i]
```

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> pre(n, 1), suf(n, 1);
    for (int i = 1; i < n; i++)      pre[i] = pre[i - 1] * nums[i - 1];   // left of i
    for (int i = n - 2; i >= 0; i--) suf[i] = suf[i + 1] * nums[i + 1];   // right of i

    vector<int> res(n);
    for (int i = 0; i < n; i++) res[i] = pre[i] * suf[i];
    return res;
}
```

- **Time:** O(n), three passes
- **Space:** O(n) extra for `pre` and `suf`
- **Why better:** no division, and zeros need no special cases. A zero just makes every prefix or suffix that includes it 0. Every product it computes is a prefix or suffix product, so nothing can overflow.

---

## Best Approach (Optimized): Prefix in Output + Running Suffix

> Same idea, but store the prefix products in the output array, then sweep right-to-left with one `suffix` variable.

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> res(n, 1);

    int prefix = 1;                          // product of everything LEFT of i
    for (int i = 0; i < n; i++) {
        res[i] = prefix;                     // write first...
        prefix *= nums[i];                   // ...then include nums[i] for the next index
    }

    int suffix = 1;                          // product of everything RIGHT of i
    for (int i = n - 1; i >= 0; i--) {
        res[i] *= suffix;
        suffix *= nums[i];
    }
    return res;
}
```

```
nums = [1, 2, 3, 4]

pass 1 (left → right):   res = [1, 1, 2, 6]       prefix ends at 24
pass 2 (right → left):   i=3: res[3] = 6 × 1  = 6     suffix → 4
                         i=2: res[2] = 2 × 4  = 8     suffix → 12
                         i=1: res[1] = 1 × 12 = 12    suffix → 24
                         i=0: res[0] = 1 × 24 = 24
result:                  [24, 12, 8, 6]
```

- **Time:** O(n), two passes
- **Space:** O(1) extra. Only `prefix` and `suffix`, because the output array doesn't count.
- **Why best:** meets both rules (no division, O(1) extra space) and the follow-up. This is the answer to give in an interview.

> **Order matters in each loop:** write `res[i]` **before** multiplying `nums[i]` in, so index i never includes itself.

---

## Key Takeaways

- **"Everything except i" = (everything left of i) × (everything right of i).** This prefix × suffix split works for products, sums, max, gcd, and more.
- **Division is the trap answer.** It needs special cases for zeros, risks overflow, and is banned here. Mention it, then move on.
- **Turn an O(n) array into O(1) space:** store one direction in the output array, and carry the other direction in a single variable.
- **Write before you update** in a running-product loop, or index i counts itself.
- **Related:** Trapping Rain Water (prefix max + suffix max), Range Sum Query (prefix sums), Maximum Product Subarray. See the [Prefix Sums notes](../../notes/prefix-sums-cpp.html).
