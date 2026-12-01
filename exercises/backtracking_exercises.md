# Backtracking

> Preliminary exercise set (version 0.1). All problems are from LeetCode.
> Solutions are hidden in collapsible blocks: **read the theory, then try each problem on your own first**.
> Solutions are in C#. You should be comfortable with recursion and DFS before starting (see [`graph_exercises.md`](graph_exercises.md)).

## Reading material

| Topic | Reading |
|---|---|
| Introduction to backtracking | [GeeksforGeeks – Introduction to Backtracking](https://www.geeksforgeeks.org/introduction-to-backtracking-2/) |
| N-Queens, step by step (exercise 8) | [GeeksforGeeks – N Queen Problem](https://www.geeksforgeeks.org/n-queen-problem-backtracking-3/) |
| Complete search with recursion (competitive programming view) | [USACO Guide – Complete Search with Recursion](https://usaco.guide/bronze/complete-rec) |
| Book chapter (generating subsets, permutations, backtracking, pruning) | [Competitive Programmer's Handbook](https://usaco.guide/CPH.pdf), chapter 5 "Complete search" |
| Many problems explained with the same template | [LeetCode Discuss – Backtracking algorithm + problems to practice](https://leetcode.com/discuss/study-guide/1405817/Backtracking-algorithm-%2B-problems-to-practice) |

---

## Contents

| # | Problem | Difficulty | Key idea |
|---|---|---|---|
| 1 | [78. Subsets](https://leetcode.com/problems/subsets/) | Medium | Take it or leave it |
| 2 | [46. Permutations](https://leetcode.com/problems/permutations/) | Medium | Choose the next unused element |
| 3 | [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Medium | Old phone keyboards |
| 4 | [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | Medium | Pruning invalid branches early |
| 5 | [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | Medium | Reusing elements, stopping when you overshoot |
| 6 | [79. Word Search](https://leetcode.com/problems/word-search/) | Medium | Backtracking on a grid |
| 7 | [1219. Path with Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/) | Medium | Exploring a gold mine |
| 8 | [51. N-Queens](https://leetcode.com/problems/n-queens/) | Hard | Challenge: the classic puzzle |

---

# Theory

## The idea

**Backtracking** builds a solution **step by step**. At each step:

1. **Choose** one of the available options.
2. **Explore**: continue building the rest of the solution with recursion.
3. **Undo** the choice (this is the "back" in backtracking) and try the next option.

It's like walking through a maze: at each fork you take a path, and if you hit a dead end you **go back** to the last fork and try another one.

## The decision tree

Every backtracking algorithm walks through a tree of decisions. For example, generating all subsets of `[1, 2, 3]` ("is element $i$ in or out?"):

```
                         []
               /                    \
          skip 1                    take 1
            []                       [1]
          /     \                  /      \
     skip 2   take 2          skip 2     take 2
       []       [2]             [1]       [1,2]
      /  \     /   \           /   \      /    \
    []  [3]  [2]  [2,3]      [1]  [1,3] [1,2] [1,2,3]
```

Each **leaf** is one complete solution. The recursion explores this tree in **DFS** order.

## Pruning

Exploring the whole tree is exponential. **Pruning** means stopping as soon as you know a branch **can't** lead to a valid solution, so its whole subtree is skipped. Good pruning is what makes backtracking fast enough. Examples:

- In exercise 4, you never close a parenthesis that wasn't opened.
- In exercise 5, you stop as soon as the sum goes over the target.
- In exercise 8, you never place a queen where she's already attacked.

## Template

Almost every problem in this file follows this shape:

```csharp
void Backtrack(State current, List<Answer> results) {
    // 1. Is the solution complete?
    if (IsComplete(current)) {
        results.Add(Copy(current));   // save a COPY: current keeps changing
        return;
    }

    // 2. Try every option for the next step
    foreach (Option option in Options(current)) {
        if (!IsValid(current, option)) continue;   // pruning

        Apply(current, option);          // choose
        Backtrack(current, results);     // explore
        Undo(current, option);           // undo
    }
}
```

> **Classic bug:** adding `current` to the results instead of **a copy**. Since `current` is the same list that keeps being modified, every saved answer ends up empty (or identical) at the end.

## Complexity

Backtracking is usually **exponential**: $O(2^n)$ for subsets, $O(n!)$ for permutations, and so on. That's fine because these problems have small inputs (often $n \le 10$ to $20$). If the input is large and the subproblems repeat, it's a sign you need **dynamic programming** instead (see [`dp_exercises.md`](dp_exercises.md)).

| | Backtracking | Dynamic programming |
|---|---|---|
| Goal | list **all** solutions, or find one that satisfies constraints | count solutions or find the **best** one |
| Subproblems repeat? | not necessarily | yes, that's the whole point |
| Typical complexity | exponential | polynomial |

---

# Exercises

## 1. Subsets (78) — Medium

**Summary:** given an array of **distinct** integers, return **all** its subsets (the power set), including the empty one.

**Hint:** go through the elements one by one. For each one there are two choices: it's in the subset or it isn't. That's exactly the decision tree in the theory section.

<details>
<summary>Solution</summary>

**Idea:** `index` says which element we're deciding on. When `index` reaches the end, every element has been decided and `current` is a complete subset.

**Complexity:** $O(n \cdot 2^n)$: there are $2^n$ subsets and copying each one costs $O(n)$.

```csharp
public class Solution {
    private void Backtrack(int[] nums, int index, List<int> current, List<IList<int>> result) {
        // Every element has been decided: save a copy of this subset
        if (index == nums.Length) {
            result.Add(new List<int>(current));
            return;
        }

        // Choice 1: don't take nums[index]
        Backtrack(nums, index + 1, current, result);

        // Choice 2: take nums[index]
        current.Add(nums[index]);                    // choose
        Backtrack(nums, index + 1, current, result); // explore
        current.RemoveAt(current.Count - 1);         // undo
    }

    public IList<IList<int>> Subsets(int[] nums) {
        List<IList<int>> result = new List<IList<int>>();
        Backtrack(nums, 0, new List<int>(), result);
        return result;
    }
}
```
</details>

---

## 2. Permutations (46) — Medium

**Summary:** given an array of **distinct** integers, return all possible orderings (permutations).

**Hint:** build the permutation position by position. At each position, try every element that **hasn't been used yet**. Keep a `used` array to know which ones are taken.

<details>
<summary>Solution</summary>

**Idea:** `current` is the permutation being built. In each call, try every unused element in the next position, mark it as used, recurse, and then unmark it.

**Complexity:** $O(n \cdot n!)$.

```csharp
public class Solution {
    private void Backtrack(int[] nums, bool[] used, List<int> current, List<IList<int>> result) {
        // All positions are filled: save a copy
        if (current.Count == nums.Length) {
            result.Add(new List<int>(current));
            return;
        }

        for (int i = 0; i < nums.Length; i++) {
            if (used[i]) continue;   // already placed in this permutation

            // Choose
            used[i] = true;
            current.Add(nums[i]);

            // Explore
            Backtrack(nums, used, current, result);

            // Undo
            current.RemoveAt(current.Count - 1);
            used[i] = false;
        }
    }

    public IList<IList<int>> Permute(int[] nums) {
        List<IList<int>> result = new List<IList<int>>();
        bool[] used = new bool[nums.Length];
        Backtrack(nums, used, new List<int>(), result);
        return result;
    }
}
```
</details>

---

## 3. Letter Combinations of a Phone Number (17) — Medium

**Summary:** on old phone keyboards, each digit from 2 to 9 has some letters (`2 = "abc"`, `3 = "def"`, ..., `7 = "pqrs"`, `9 = "wxyz"`). Given a string of digits, return all the words (letter combinations) it could represent. Example: `"23"` gives `"ad", "ae", "af", "bd", ..., "cf"`.

**Hint:** one digit per level of the tree. At each level, try each letter of that digit.

<details>
<summary>Solution</summary>

**Idea:** `index` is the digit we're choosing a letter for. When all digits have a letter, save the word.

**Complexity:** $O(4^n \cdot n)$: at most 4 letters per digit.

```csharp
using System.Text;

public class Solution {
    // Letters of each key. Index = digit.
    private string[] keys = { "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz" };

    private void Backtrack(string digits, int index, StringBuilder current, List<string> result) {
        // Every digit has a letter: save the word
        if (index == digits.Length) {
            result.Add(current.ToString());
            return;
        }

        string letters = keys[digits[index] - '0'];

        foreach (char letter in letters) {
            current.Append(letter);                          // choose
            Backtrack(digits, index + 1, current, result);   // explore
            current.Length--;                                // undo (remove last char)
        }
    }

    public IList<string> LetterCombinations(string digits) {
        List<string> result = new List<string>();
        if (digits.Length == 0) return result;   // no digits: no words

        Backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }
}
```
</details>

---

## 4. Generate Parentheses (22) — Medium

**Summary:** given `n`, generate all strings of `n` pairs of **well-formed** parentheses. For `n = 3`: `"((()))", "(()())", "(())()", "()(())", "()()()"`.

**Hint:** you could generate all $2^{2n}$ strings of `(` and `)` and keep the valid ones, but it's much better to **never build an invalid one**. When can you add a `(`? When can you add a `)`?

<details>
<summary>Solution</summary>

**Idea:** keep count of how many `(` and `)` have been used:
- You can add `(` if `open < n`.
- You can add `)` only if `close < open` (there's an unmatched `(` to close).

These two rules are the **pruning**: every string that gets built is valid, so no time is wasted on invalid ones.

```csharp
using System.Text;

public class Solution {
    private void Backtrack(int n, int open, int close, StringBuilder current, List<string> result) {
        // Used all n pairs: the string is complete and valid
        if (current.Length == 2 * n) {
            result.Add(current.ToString());
            return;
        }

        // Option 1: open a new parenthesis
        if (open < n) {
            current.Append('(');
            Backtrack(n, open + 1, close, current, result);
            current.Length--;   // undo
        }

        // Option 2: close one (only if there's something to close)
        if (close < open) {
            current.Append(')');
            Backtrack(n, open, close + 1, current, result);
            current.Length--;   // undo
        }
    }

    public IList<string> GenerateParenthesis(int n) {
        List<string> result = new List<string>();
        Backtrack(n, 0, 0, new StringBuilder(), result);
        return result;
    }
}
```
</details>

---

## 5. Combination Sum (39) — Medium

**Summary:** given a list of **distinct** numbers (`candidates`) and a `target`, return all the combinations that add up to `target`. **Each number can be used as many times as you want.** `[2, 2, 3]` and `[3, 2, 2]` count as the same combination.

**Hint:** two things to figure out. (1) To avoid repeated combinations in a different order, only allow choosing numbers from the current position **onward**. (2) To allow reusing a number, after choosing `candidates[i]` the next call starts again at `i`, not at `i + 1`.

<details>
<summary>Solution</summary>

**Idea:**
- `remaining` = how much is still missing to reach the target.
- `start` = the first candidate we're allowed to use (this keeps combinations in a fixed order, so there are no repeats).
- If we **sort** the candidates first, as soon as one is bigger than `remaining`, all the following ones are too, and we can stop the loop. That's the pruning.

```csharp
public class Solution {
    private void Backtrack(int[] candidates, int start, int remaining,
                           List<int> current, List<IList<int>> result) {
        // Exact sum reached
        if (remaining == 0) {
            result.Add(new List<int>(current));
            return;
        }

        for (int i = start; i < candidates.Length; i++) {
            // Sorted array: if this one is too big, so are the rest
            if (candidates[i] > remaining) break;

            current.Add(candidates[i]);                                         // choose
            Backtrack(candidates, i, remaining - candidates[i], current, result); // explore (i, not i + 1: can reuse it)
            current.RemoveAt(current.Count - 1);                                // undo
        }
    }

    public IList<IList<int>> CombinationSum(int[] candidates, int target) {
        Array.Sort(candidates);   // needed for the pruning
        List<IList<int>> result = new List<IList<int>>();
        Backtrack(candidates, 0, target, new List<int>(), result);
        return result;
    }
}
```
</details>

---

## 6. Word Search (79) — Medium

**Summary:** given a grid of letters and a word, check if the word can be formed by moving between **adjacent cells** (up, down, left, right). The same cell **can't be used twice** in the same word.

**Hint:** try starting from every cell. From there, it's a DFS that only continues if the next letter matches. The difference with a normal DFS: when you return, you have to **unmark** the cell, because a different path might need it.

<details>
<summary>Solution</summary>

**Idea:** `Search(r, c, k)` checks if the word, starting at letter `k`, can be formed starting at cell `(r, c)`. To mark a cell as "in use", temporarily replace its letter with `'#'` and restore it when coming back.

**Complexity:** $O(R \cdot C \cdot 3^L)$, where $L$ is the word length: from each cell you continue in at most 3 new directions (you don't go back to where you came from).

```csharp
public class Solution {
    private int rows;
    private int cols;

    private bool Search(char[][] board, string word, int r, int c, int k) {
        // All letters found
        if (k == word.Length) return true;

        // Out of the board, or the letter doesn't match (a '#' never matches)
        if (r < 0 || r >= rows || c < 0 || c >= cols) return false;
        if (board[r][c] != word[k]) return false;

        // Choose: mark this cell as used
        char saved = board[r][c];
        board[r][c] = '#';

        // Explore the 4 neighbors with the next letter
        bool found = Search(board, word, r + 1, c, k + 1)
                  || Search(board, word, r - 1, c, k + 1)
                  || Search(board, word, r, c + 1, k + 1)
                  || Search(board, word, r, c - 1, k + 1);

        // Undo: give the letter back so other paths can use it
        board[r][c] = saved;

        return found;
    }

    public bool Exist(char[][] board, string word) {
        rows = board.Length;
        cols = board[0].Length;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (Search(board, word, r, c, 0)) return true;
            }
        }
        return false;
    }
}
```
</details>

---

## 7. Path with Maximum Gold (1219) — Medium

**Summary:** you're a miner in a gold mine, represented as a grid where each cell has some amount of gold (`0` = empty). You can start and stop at **any** cell with gold. From a cell you can move up, down, left or right, you collect all the gold of every cell you step on, you **can't visit the same cell twice**, and you can never step on a cell with `0` gold. What's the most gold you can collect?

**Hint:** it's very similar to exercise 6. Try starting from every cell with gold, explore all paths with DFS, and remember to undo the "visited" mark when you come back.

<details>
<summary>Solution</summary>

**Idea:** `Collect(r, c)` returns the most gold you can get **starting** at `(r, c)`. To mark the cell as visited, temporarily set it to `0` (which also means "can't step here"), explore the 4 directions, keep the best, and restore the gold.

The problem guarantees there are at most 25 cells with gold, which is why trying everything is fast enough.

```csharp
public class Solution {
    private int rows;
    private int cols;

    // Most gold that can be collected starting at (r, c)
    private int Collect(int[][] grid, int r, int c) {
        // Out of the mine, or no gold here (empty or already visited)
        if (r < 0 || r >= rows || c < 0 || c >= cols) return 0;
        if (grid[r][c] == 0) return 0;

        // Choose: take the gold and mark the cell as visited
        int gold = grid[r][c];
        grid[r][c] = 0;

        // Explore: best continuation in each of the 4 directions
        int best = 0;
        best = Math.Max(best, Collect(grid, r + 1, c));
        best = Math.Max(best, Collect(grid, r - 1, c));
        best = Math.Max(best, Collect(grid, r, c + 1));
        best = Math.Max(best, Collect(grid, r, c - 1));

        // Undo: put the gold back for other paths
        grid[r][c] = gold;

        return gold + best;
    }

    public int GetMaximumGold(int[][] grid) {
        rows = grid.Length;
        cols = grid[0].Length;
        int answer = 0;

        // Try starting from every cell that has gold
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != 0) {
                    answer = Math.Max(answer, Collect(grid, r, c));
                }
            }
        }
        return answer;
    }
}
```
</details>

---

## 8. N-Queens (51) — Hard (challenge)

**Summary:** place `n` queens on an `n x n` chessboard so that **no two queens attack each other** (no two in the same row, column or diagonal). Return all the solutions, each one as a list of strings where `'Q'` is a queen and `'.'` is an empty square.

**Hint:** each row must have exactly one queen, so go **row by row** and only choose the column. Before placing a queen, check that its column and both diagonals are free. How can you tell quickly that two squares are on the same diagonal?

<details>
<summary>Solution</summary>

**Idea:** place one queen per row. For a square $(r, c)$:
- All the squares on its "\\" diagonal have the same value of $r - c$.
- All the squares on its "/" diagonal have the same value of $r + c$.

So we keep three arrays of booleans: used columns, used "\\" diagonals and used "/" diagonals. Checking whether a square is attacked is $O(1)$. Since $r - c$ can be negative, we add $n - 1$ to use it as an array index.

**Complexity:** roughly $O(n!)$ in the worst case, but the pruning cuts most branches. LeetCode uses $n \le 9$.

```csharp
public class Solution {
    private int n;
    private char[][] board;
    private bool[] colUsed;
    private bool[] diagUsed;      // "\" diagonals: index r - c + n - 1
    private bool[] antiDiagUsed;  // "/" diagonals: index r + c
    private List<IList<string>> result;

    private void PlaceRow(int r) {
        // A queen in every row: save this board
        if (r == n) {
            List<string> solution = new List<string>();
            for (int i = 0; i < n; i++) {
                solution.Add(new string(board[i]));
            }
            result.Add(solution);
            return;
        }

        for (int c = 0; c < n; c++) {
            int d = r - c + n - 1;
            int a = r + c;

            // Pruning: this square is attacked
            if (colUsed[c] || diagUsed[d] || antiDiagUsed[a]) continue;

            // Choose: place the queen
            board[r][c] = 'Q';
            colUsed[c] = true;
            diagUsed[d] = true;
            antiDiagUsed[a] = true;

            // Explore: next row
            PlaceRow(r + 1);

            // Undo: remove the queen
            board[r][c] = '.';
            colUsed[c] = false;
            diagUsed[d] = false;
            antiDiagUsed[a] = false;
        }
    }

    public IList<IList<string>> SolveNQueens(int n) {
        this.n = n;
        result = new List<IList<string>>();
        colUsed = new bool[n];
        diagUsed = new bool[2 * n - 1];
        antiDiagUsed = new bool[2 * n - 1];

        // Empty board
        board = new char[n][];
        for (int i = 0; i < n; i++) {
            board[i] = new char[n];
            Array.Fill(board[i], '.');
        }

        PlaceRow(0);
        return result;
    }
}
```
</details>

---

## More practice

- [CSES Problem Set](https://cses.fi/problemset/), section "Introductory Problems": "Creating Strings" (permutations) and "Chessboard and Queens" (8 queens with blocked squares).
- [USACO Guide – Complete Search with Recursion](https://usaco.guide/bronze/complete-rec): practice problems sorted by difficulty.

## To do in future versions (ideas)

- Subsets II (90) and Permutations II (47): the same problems but with repeated elements.
- Palindrome Partitioning (131).
- Sudoku Solver (37).
- From backtracking to DP: memoizing a backtracking solution.
