# Valid Sudoku

| Link | Difficulty | Topic | Status |
|------|------------|-------|--------|
| [LeetCode 36](https://leetcode.com/problems/valid-sudoku/) | Medium | Array & Hashing | Saw solution 👀 (read a solution, then wrote it myself) |

## Problem

Given a partly filled 9 × 9 Sudoku `board` (`'1'`–`'9'` or `'.'` for empty), return `true` if the **filled cells** break no rule:

1. Each **row** has no repeated digit.
2. Each **column** has no repeated digit.
3. Each of the nine **3 × 3 boxes** has no repeated digit.

It does **not** ask whether the puzzle can be solved. Only check the digits already on the board.

## Quick Revision

The board is always 9 × 9, so every approach is O(81) = **O(1)**. For a general n × n board, time is O(n²).

| | Approach | One-liner | Time | Space |
|---|----------|-----------|------|-------|
| Mine | 27 Hash Sets (one pass) | Keep a "seen" set for each row, column and box; for each digit, check all three sets, then insert into all three. | O(1) (O(n²)) | O(1) (O(n²)) |
| Better | 27 Boolean Arrays | Same idea, but `seen[group][digit]` as `bool[9][9]`, since the digits are only 1–9. No hashing. | O(1) (O(n²)) | O(1) (O(n²)) |
| Best | 27 Bitmasks | Each row, column and box is one `int`; bit `d` set means digit `d + 1` was seen. Check with `&`, mark with `\|=`. | O(1) (O(n²)) | O(1) (O(n)) |

---

## How to Think of It

This is the part to remember, since this one was solved after reading a solution.

1. **Three rules → three kinds of "have I seen this digit already?" checks.** "Have I seen it?" is a hash set question, which is why this problem sits in Arrays & Hashing.
2. **There are 9 rows, 9 columns and 9 boxes**, so keep 27 small "seen" sets: `rows[9]`, `cols[9]`, `boxes[9]`.
3. **Rows and columns are easy to index** (`r` and `c`). The only new idea is **which box a cell belongs to**:

```
box = (r / 3) * 3 + (c / 3)

            c/3 = 0   c/3 = 1   c/3 = 2
r/3 = 0  →   box 0     box 1     box 2
r/3 = 1  →   box 3     box 4     box 5
r/3 = 2  →   box 6     box 7     box 8

r / 3 picks the band of boxes (0, 1 or 2), × 3 skips the boxes in the bands above,
c / 3 picks the box within the band.

e.g. cell (4, 7):  (4/3)*3 + 7/3 = 1*3 + 2 = box 5
```

4. **One pass over all 81 cells.** For each digit, if it's already in its row's, column's **or** box's set, return `false`. Otherwise add it to all three.

> **The naive version first:** three separate passes (check every row, then every column, then every box), each with a fresh set. It works and is the same O(81), but it's three loops of near-identical code. The one-pass version does all three checks per cell.

---

## My Approach: 27 Hash Sets (one pass)

> Keep a "seen" set for each row, column and box; for each digit, check all three sets, then insert into all three.

```cpp
bool isValidSudoku(vector<vector<char>>& board) {
        // set for one row ,column and box
        unordered_set<char> rows[9];
        unordered_set<char> cols[9];
        unordered_set<char>
            boxes[9]; // Create an array of 9 unordered_set<char> containers.
        for (int r = 0; r < 9; ++r) {
            for (int c = 0; c < 9; ++c) {
                // continue when '.' find
                if (board[r][c] == '.')
                    continue;

                char value = board[r][c];
                int boxIndex = (r / 3) * 3 + (c / 3);

                // 1. Sudoku has 9 boxes (3x3 subgrids)
                //
                // +-------+-------+-------+
                // | Box 0 | Box 1 | Box 2 |
                // +-------+-------+-------+
                // | Box 3 | Box 4 | Box 5 |
                // +-------+-------+-------+
                // | Box 6 | Box 7 | Box 8 |
                // +-------+-------+-------+
                //
                // Each box contains 3 rows and 3 columns.
                //
                // Box 0 -> Rows 0-2, Columns 0-2
                // Box 1 -> Rows 0-2, Columns 3-5
                // Box 2 -> Rows 0-2, Columns 6-8
                // Box 3 -> Rows 3-5, Columns 0-2
                // Box 4 -> Rows 3-5, Columns 3-5
                // Box 5 -> Rows 3-5, Columns 6-8
                // Box 6 -> Rows 6-8, Columns 0-2
                // Box 7 -> Rows 6-8, Columns 3-5
                // Box 8 -> Rows 6-8, Columns 6-8

                // check value present in same box , row or column
                if (rows[r].count(value) || cols[c].count(value) ||
                    boxes[boxIndex].count(value)) {
                    return false;
                }

                rows[r].insert(value);
                cols[c].insert(value);
                boxes[boxIndex].insert(value);

                // Example - Input 1 : After traversing the entire Sudoku board:
                //
                // boxes[0] -> { '5', '3', '6', '9', '8' }
                // boxes[1] -> { '7', '1', '9', '5', '6' }
                // boxes[2] -> { '6' }
                //
                // boxes[3] -> { '8', '4', '7' }
                // boxes[4] -> { '6', '8', '3', '2' }
                // boxes[5] -> { '3', '1', '6' }
                //
                // boxes[6] -> { '6' }
                // boxes[7] -> { '4', '1', '9' }
                // boxes[8] -> { '2', '8', '5', '7', '9' }
            }
        }

        return true;
    }
```

- **Time:** O(81) = O(1). Each cell does up to 3 lookups and 3 inserts.
- **Space:** O(1). 27 sets holding at most 9 digits each.

## Review Notes

- ✅ **Correct, in one pass.** Skipping `'.'` first, then checking all three sets before inserting, is exactly right.
- ✅ **The box index formula** `(r / 3) * 3 + (c / 3)` and the box map in the comments are correct. That map is the most useful part of these notes.
- ⚠️ **Two lines of the "after traversing" example are off** (checked against LeetCode's Example 1):
  - `boxes[1]` should be `{ '7', '1', '9', '5' }`. There is no `'6'` in rows 0–2, columns 3–5.
  - `boxes[7]` should be `{ '4', '1', '9', '8' }`. The `'8'` at row 8, column 4 is missing.

  The code is fine. Only the comment is wrong, but wrong examples are easy to memorise by accident.
- ✂️ **`count` then `insert` does two hash operations per set.** `insert()` already reports whether the value was new (`.second`), the same trick as in Contains Duplicate:
  ```cpp
  if (!rows[r].insert(value).second || !cols[c].insert(value).second ||
      !boxes[boxIndex].insert(value).second) return false;
  ```
  If the row insert succeeds but the column check fails, the row set has an extra digit, but that doesn't matter because the function returns immediately.
- ✂️ **A hash set is heavy for 9 possible values.** The digits are `'1'`–`'9'`, so `digit - '1'` gives an index 0–8, and a plain `bool` array does the same job with no hashing. That's the Better approach.

---

## Better Approach: 27 Boolean Arrays

> Same idea, but `seen[group][digit]` as `bool[9][9]`, since the digits are only 1–9. No hashing.

```cpp
bool isValidSudoku(vector<vector<char>>& board) {
    bool rows[9][9] = {}, cols[9][9] = {}, boxes[9][9] = {};   // [group][digit], all false
    for (int r = 0; r < 9; r++) {
        for (int c = 0; c < 9; c++) {
            if (board[r][c] == '.') continue;
            int d = board[r][c] - '1';                         // '1'..'9' -> 0..8
            int b = (r / 3) * 3 + c / 3;
            if (rows[r][d] || cols[c][d] || boxes[b][d]) return false;
            rows[r][d] = cols[c][d] = boxes[b][d] = true;
        }
    }
    return true;
}
```

- **Time:** O(81) = O(1), but each check is a plain array read instead of a hash.
- **Space:** 3 × 81 bools = O(1)
- **Why better:** same logic, but there's no hashing, no allocation, and the code is shorter. When the keys are a small fixed range, **an array beats a hash set**, just like `int count[26]` in Valid Anagram.

---

## Best Approach (Optimized): 27 Bitmasks

> Each row, column and box is one `int`; bit `d` set means digit `d + 1` was seen. Check with `&`, mark with `|=`.

```cpp
bool isValidSudoku(vector<vector<char>>& board) {
    int rows[9] = {}, cols[9] = {}, boxes[9] = {};             // bit d set = digit d+1 seen
    for (int r = 0; r < 9; r++) {
        for (int c = 0; c < 9; c++) {
            if (board[r][c] == '.') continue;
            int bit = 1 << (board[r][c] - '1');                // '5' -> 1 << 4 = 0b000010000
            int b = (r / 3) * 3 + c / 3;
            if ((rows[r] & bit) || (cols[c] & bit) || (boxes[b] & bit)) return false;
            rows[r] |= bit;
            cols[c] |= bit;
            boxes[b] |= bit;
        }
    }
    return true;
}
```

```
row 0 = "53..7...."

start         rows[0] = 0b000000000
'5' → bit 4   rows[0] = 0b000010000
'3' → bit 2   rows[0] = 0b000010100
'7' → bit 6   rows[0] = 0b001010100
another '5'?  rows[0] & 0b000010000 ≠ 0  → duplicate → return false
```

- **Time:** O(81) = O(1)
- **Space:** 27 ints = O(1). For a general n × n board (n ≤ 32), that's O(n) instead of O(n²).
- **Why best:** the whole "seen" set for a row is a single integer, so checking and marking are single bit operations. It's the smallest and fastest version, and a nice thing to mention after the boolean-array answer.

---

## Key Takeaways

- **One "seen" set per constraint group:** 9 rows + 9 columns + 9 boxes = 27 sets, filled in one pass.
- **Box index = `(r / 3) * 3 + (c / 3)`.** The row band picks the group of three boxes, and the column band picks the box within it. Memorise this, because it comes back in Sudoku Solver and other grid problems.
- **Skip `'.'` first,** then check all three groups **before** inserting.
- **Small fixed key range → array or bitmask instead of a hash set.** Digits 1–9 map to indices 0–8 with `ch - '1'`.
- **`insert().second`** tells you if a value was new, which replaces a separate `count` check.
- **Validity ≠ solvability.** This problem only checks the digits already placed. Sudoku Solver (LeetCode 37) is the backtracking follow-up.
