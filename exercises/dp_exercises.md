# Dynamic Programming (DP)

> Preliminary exercise set (version 0.1). All problems are from LeetCode.
> Solutions are hidden in collapsible blocks: **read the theory, then try each problem on your own first**.
> Solutions are in C#. It helps to have done [`backtracking_exercises.md`](backtracking_exercises.md) first: many DP solutions start as a backtracking solution that is too slow.

## Reading material

| Topic | Reading |
|---|---|
| Introduction to DP | [GeeksforGeeks – Introduction to Dynamic Programming](https://www.geeksforgeeks.org/introduction-to-dynamic-programming-data-structures-and-algorithm-tutorials/) |
| Memoization vs. tabulation | [GeeksforGeeks – Tabulation vs Memoization](https://www.geeksforgeeks.org/tabulation-vs-memoization/) |
| Introduction to DP (competitive programming view, with practice problems) | [USACO Guide – Introduction to DP](https://usaco.guide/gold/intro-dp) |
| Knapsack-type problems (exercises 5 and 6) | [USACO Guide – Knapsack DP](https://usaco.guide/gold/knapsack) and [GeeksforGeeks – 0/1 Knapsack](https://www.geeksforgeeks.org/0-1-knapsack-problem-dp-10/) |
| Grid problems (exercises 2 and 3) | [USACO Guide – Paths on Grids](https://usaco.guide/gold/paths-grids) |
| Longest Common Subsequence (exercise 7) | [GeeksforGeeks – Longest Common Subsequence](https://www.geeksforgeeks.org/longest-common-subsequence-dp-4/) |
| Book chapter (more formal) | [Competitive Programmer's Handbook](https://usaco.guide/CPH.pdf), chapter 7 "Dynamic programming" |

---

## Contents

| # | Problem | Difficulty | Key idea |
|---|---|---|---|
| 1 | [198. House Robber](https://leetcode.com/problems/house-robber/) | Medium | First DP: take it or skip it |
| 2 | [62. Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium | Counting paths on a grid |
| 3 | [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | Medium | Cheapest path on a grid |
| 4 | [91. Decode Ways](https://leetcode.com/problems/decode-ways/) | Medium | Counting ways to read a secret message |
| 5 | [322. Coin Change](https://leetcode.com/problems/coin-change/) | Medium | Fewest coins (unbounded knapsack) |
| 6 | [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | Medium | Split a treasure fairly (0/1 knapsack) |
| 7 | [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | DP on two strings |

---

# Theory

## The idea

Many problems can be solved by trying every possibility with recursion (backtracking). The problem is that this recursion often **solves the same subproblem many times**, and the running time explodes exponentially.

**Dynamic programming = recursion + remembering the answers you already computed.** Each subproblem is solved **only once**, its answer is stored in a table, and the next time it's needed you just look it up.

A problem can be solved with DP when it has two properties:

1. **Optimal substructure:** the answer to the big problem can be built from the answers to smaller problems.
2. **Overlapping subproblems:** the same smaller problems show up again and again.

## Running example: the frog

> There are $n$ stones in a row with heights $h_0, h_1, \dots, h_{n-1}$. A frog starts on stone $0$ and wants to reach stone $n-1$. From stone $i$ it can jump to stone $i+1$ or to stone $i+2$, and a jump from $i$ to $j$ costs $|h_i - h_j|$. What's the minimum total cost?

(This is problem A of the [AtCoder Educational DP Contest](https://atcoder.jp/contests/dp), a very good set to keep practicing.)

### Step 1: define the state

"What does one cell of my table mean?" This is the most important step.

$$
dp[i] = \text{minimum cost to reach stone } i
$$

### Step 2: find the transition (recurrence)

"How do I compute $dp[i]$ from smaller states?" Look at the **last decision**: to land on stone $i$, the frog came either from $i-1$ or from $i-2$.

$$
dp[i] = \min\Big(dp[i-1] + |h_i - h_{i-1}|,\;\; dp[i-2] + |h_i - h_{i-2}|\Big)
$$

### Step 3: base cases

The smallest states, which you know without computing:

$$
dp[0] = 0, \qquad dp[1] = |h_1 - h_0|
$$

### Step 4: order and answer

Fill the table so that when you compute a state, the states it depends on are already done (here: from left to right). The answer is $dp[n-1]$.

## Three ways to write it

**1. Plain recursion (correct but slow).** Each call makes two more calls, so it's $O(2^n)$. The same `MinCost(i)` gets computed over and over.

```csharp
int MinCost(int[] h, int i) {
    if (i == 0) return 0;
    if (i == 1) return Math.Abs(h[1] - h[0]);

    int fromOne = MinCost(h, i - 1) + Math.Abs(h[i] - h[i - 1]);
    int fromTwo = MinCost(h, i - 2) + Math.Abs(h[i] - h[i - 2]);
    return Math.Min(fromOne, fromTwo);
}
```

**2. Top-down (memoization).** Same recursion, but save each answer the first time it's computed. Now each state is computed once: $O(n)$.

```csharp
int[] memo;   // memo[i] = -1 means "not computed yet"

int MinCost(int[] h, int i) {
    if (i == 0) return 0;
    if (i == 1) return Math.Abs(h[1] - h[0]);

    if (memo[i] != -1) return memo[i];   // already computed: reuse it

    int fromOne = MinCost(h, i - 1) + Math.Abs(h[i] - h[i - 1]);
    int fromTwo = MinCost(h, i - 2) + Math.Abs(h[i] - h[i - 2]);
    memo[i] = Math.Min(fromOne, fromTwo);  // save before returning
    return memo[i];
}
```

**3. Bottom-up (tabulation).** No recursion: fill the table in order with a loop. Also $O(n)$, and it doesn't risk a stack overflow.

```csharp
int FrogMinCost(int[] h) {
    int n = h.Length;
    if (n == 1) return 0;

    int[] dp = new int[n];
    dp[0] = 0;
    dp[1] = Math.Abs(h[1] - h[0]);

    for (int i = 2; i < n; i++) {
        int fromOne = dp[i - 1] + Math.Abs(h[i] - h[i - 1]);
        int fromTwo = dp[i - 2] + Math.Abs(h[i] - h[i - 2]);
        dp[i] = Math.Min(fromOne, fromTwo);
    }
    return dp[n - 1];
}
```

| | Top-down (memoization) | Bottom-up (tabulation) |
|---|---|---|
| How it's written | recursion + a cache | loops + a table |
| Easier to come up with | usually yes (start from the brute force) | needs the right filling order |
| Computes | only the states it needs | every state |
| Risk | stack overflow with very deep recursion | none |

**Complexity of a DP:** $(\text{number of states}) \times (\text{work per transition})$. Frog: $n$ states, $O(1)$ each, so $O(n)$.

## Recipe for any DP problem

1. Write the brute force recursion first (what are the choices at each step?).
2. Identify which parameters change between calls. Those parameters **are the state**.
3. Write the recurrence and the base cases.
4. Add memoization, or turn it into a table filled with loops.

---

# Exercises

## 1. House Robber (198) — Medium

**Summary:** you're a robber on a street of houses, and `nums[i]` is the money in house `i`. If you rob **two adjacent houses**, the alarm goes off. What's the most money you can steal?

**Hint:** for each house there are only two choices: rob it or skip it. If you rob house `i`, you couldn't have robbed house `i - 1`.

<details>
<summary>Solution</summary>

**State:** $dp[i]$ = most money you can get using only houses $0..i$.

**Transition:** looking at house $i$:
- Skip it: you keep the best from the previous houses, $dp[i-1]$.
- Rob it: you get $nums[i]$, plus the best you could do up to $i-2$ (house $i-1$ is forbidden).

$$
dp[i] = \max\big(dp[i-1],\; dp[i-2] + nums[i]\big)
$$

**Base cases:** $dp[0] = nums[0]$, $dp[1] = \max(nums[0], nums[1])$.

**Complexity:** $O(n)$.

Top-down version (memoization):

```csharp
public class Solution {
    private int[] memo;

    // Best money using houses 0..i
    private int Best(int[] nums, int i) {
        if (i < 0) return 0;               // no houses: no money
        if (memo[i] != -1) return memo[i];

        int skip = Best(nums, i - 1);
        int take = Best(nums, i - 2) + nums[i];

        memo[i] = Math.Max(skip, take);
        return memo[i];
    }

    public int Rob(int[] nums) {
        memo = new int[nums.Length];
        Array.Fill(memo, -1);
        return Best(nums, nums.Length - 1);
    }
}
```

Bottom-up version (table):

```csharp
public class Solution {
    public int Rob(int[] nums) {
        int n = nums.Length;
        if (n == 1) return nums[0];

        int[] dp = new int[n];
        dp[0] = nums[0];
        dp[1] = Math.Max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            int skip = dp[i - 1];
            int take = dp[i - 2] + nums[i];
            dp[i] = Math.Max(skip, take);
        }
        return dp[n - 1];
    }
}
```
</details>

---

## 2. Unique Paths (62) — Medium

**Summary:** a robot is at the top-left corner of an `m x n` grid. It can only move **right** or **down**. How many different paths can it take to the bottom-right corner?

**Hint:** to reach a cell, the robot must come either from the cell above or from the cell to the left.

<details>
<summary>Solution</summary>

**State:** $dp[r][c]$ = number of paths from the start to cell $(r, c)$.

**Transition:**

$$
dp[r][c] = dp[r-1][c] + dp[r][c-1]
$$

**Base cases:** every cell in the first row and the first column has exactly **1** path (go straight right or straight down).

**Complexity:** $O(m \cdot n)$.

```csharp
public class Solution {
    public int UniquePaths(int m, int n) {
        int[,] dp = new int[m, n];

        // First column: only one way (always down)
        for (int r = 0; r < m; r++) dp[r, 0] = 1;
        // First row: only one way (always right)
        for (int c = 0; c < n; c++) dp[0, c] = 1;

        for (int r = 1; r < m; r++) {
            for (int c = 1; c < n; c++) {
                int fromAbove = dp[r - 1, c];
                int fromLeft = dp[r, c - 1];
                dp[r, c] = fromAbove + fromLeft;
            }
        }
        return dp[m - 1, n - 1];
    }
}
```

> Fun fact: the answer is also $\binom{m+n-2}{m-1}$, because every path is just choosing which of the $m+n-2$ moves are "down". The DP gets there without knowing any combinatorics.
</details>

---

## 3. Minimum Path Sum (64) — Medium

**Summary:** a grid of non-negative numbers. Go from the top-left to the bottom-right, moving only **right** or **down**, and minimize the sum of the numbers you step on.

**Hint:** it's exercise 2 again, but instead of **adding** the ways from above and from the left, you take the **cheaper** of the two.

<details>
<summary>Solution</summary>

**State:** $dp[r][c]$ = minimum sum to reach cell $(r, c)$ (including the cell itself).

**Transition:**

$$
dp[r][c] = grid[r][c] + \min\big(dp[r-1][c],\; dp[r][c-1]\big)
$$

**Base cases:** $dp[0][0] = grid[0][0]$. The first row can only be reached from the left, and the first column only from above.

**Complexity:** $O(m \cdot n)$.

```csharp
public class Solution {
    public int MinPathSum(int[][] grid) {
        int rows = grid.Length;
        int cols = grid[0].Length;
        int[,] dp = new int[rows, cols];

        dp[0, 0] = grid[0][0];

        // First column: can only come from above
        for (int r = 1; r < rows; r++) {
            dp[r, 0] = dp[r - 1, 0] + grid[r][0];
        }
        // First row: can only come from the left
        for (int c = 1; c < cols; c++) {
            dp[0, c] = dp[0, c - 1] + grid[0][c];
        }

        for (int r = 1; r < rows; r++) {
            for (int c = 1; c < cols; c++) {
                int fromAbove = dp[r - 1, c];
                int fromLeft = dp[r, c - 1];
                dp[r, c] = grid[r][c] + Math.Min(fromAbove, fromLeft);
            }
        }
        return dp[rows - 1, cols - 1];
    }
}
```
</details>

---

## 4. Decode Ways (91) — Medium

**Summary:** a secret message was encoded with `A = 1, B = 2, ..., Z = 26` and all the numbers were glued together. For example, `"226"` could be `"BZ"` (2 26), `"VF"` (22 6) or `"BBF"` (2 2 6), so it has 3 decodings. Given the digit string, count how many ways it can be decoded.

**Hint:** reading from left to right, the last letter you decode uses either **one digit** or **two digits**. Careful with `'0'`: no letter is `0`, and `"06"` is not a valid two-digit code.

<details>
<summary>Solution</summary>

**State:** $dp[i]$ = number of ways to decode the **first $i$ characters** of the string.

**Transition:** the last letter used either:
- **one digit**, `s[i-1]`: valid if it's not `'0'`. Then add $dp[i-1]$.
- **two digits**, `s[i-2..i-1]`: valid if that number is between 10 and 26. Then add $dp[i-2]$.

**Base case:** $dp[0] = 1$ (the empty string has exactly one way to be decoded: do nothing). This makes the sums work.

**Complexity:** $O(n)$.

```csharp
public class Solution {
    public int NumDecodings(string s) {
        int n = s.Length;
        int[] dp = new int[n + 1];
        dp[0] = 1;

        for (int i = 1; i <= n; i++) {
            // Option 1: the last letter uses one digit
            char one = s[i - 1];
            if (one != '0') {
                dp[i] += dp[i - 1];
            }

            // Option 2: the last letter uses two digits
            if (i >= 2) {
                int two = (s[i - 2] - '0') * 10 + (s[i - 1] - '0');
                if (two >= 10 && two <= 26) {
                    dp[i] += dp[i - 2];
                }
            }
        }
        return dp[n];
    }
}
```
</details>

---

## 5. Coin Change (322) — Medium

**Summary:** you have coins of certain values (`coins`), with **unlimited** coins of each value. What's the **fewest** number of coins that add up to `amount`? Return `-1` if it's impossible.

**Hint:** the "greedy" idea (always take the biggest coin that fits) **doesn't work**. Example: coins `[1, 3, 4]`, amount `6`. Greedy takes `4 + 1 + 1` (3 coins), but `3 + 3` uses only 2. Think instead: "what was the **last** coin I used?"

<details>
<summary>Solution</summary>

**State:** $dp[a]$ = fewest coins to make exactly amount $a$.

**Transition:** if the last coin used was $c$, before it you had amount $a - c$:

$$
dp[a] = \min_{c \,\in\, coins,\; c \le a} \big(dp[a - c] + 1\big)
$$

**Base case:** $dp[0] = 0$. Amounts that can't be made stay at "infinity". Here we use $amount + 1$ as infinity, because no real answer can need more than $amount$ coins.

This is an **unbounded knapsack**: each coin can be used as many times as you want.

**Complexity:** $O(amount \cdot |coins|)$.

```csharp
public class Solution {
    public int CoinChange(int[] coins, int amount) {
        int INF = amount + 1;   // impossible value: more coins than the amount itself
        int[] dp = new int[amount + 1];
        Array.Fill(dp, INF);
        dp[0] = 0;

        for (int a = 1; a <= amount; a++) {
            foreach (int coin in coins) {
                // Try using 'coin' as the last coin
                if (coin <= a && dp[a - coin] + 1 < dp[a]) {
                    dp[a] = dp[a - coin] + 1;
                }
            }
        }

        if (dp[amount] == INF) return -1;
        return dp[amount];
    }
}
```
</details>

---

## 6. Partition Equal Subset Sum (416) — Medium

**Summary:** two friends found a treasure: a list of items with values `nums`. Can they split it into **two groups with exactly the same total value**?

**Hint:** if the total is odd, it's impossible. If not, the question becomes: "is there a subset that adds up to exactly **half** the total?" For each item there are two choices: take it or don't. Unlike exercise 5, **each item can be used only once**.

<details>
<summary>Solution</summary>

Let $S$ be the total. If $S$ is odd, return `false`. Otherwise, the target is $T = S / 2$.

**State:** $can[i][s]$ = `true` if some subset of the **first $i$ items** adds up to exactly $s$.

**Transition:** for item number $i$ (value $x = nums[i-1]$):
- Don't take it: $can[i-1][s]$.
- Take it (only if $x \le s$): $can[i-1][s - x]$.

$$
can[i][s] = can[i-1][s] \;\lor\; can[i-1][s - x]
$$

**Base case:** $can[0][0] =$ `true` (with no items you can make sum 0), and $can[0][s] =$ `false` for $s > 0$.

This is the classic **0/1 knapsack**: each item is either in or out.

**Complexity:** $O(n \cdot T)$.

```csharp
public class Solution {
    public bool CanPartition(int[] nums) {
        int total = 0;
        foreach (int x in nums) total += x;

        // An odd total can't be split in two equal halves
        if (total % 2 != 0) return false;

        int target = total / 2;
        int n = nums.Length;
        bool[,] can = new bool[n + 1, target + 1];
        can[0, 0] = true;

        for (int i = 1; i <= n; i++) {
            int x = nums[i - 1];

            for (int s = 0; s <= target; s++) {
                // Option 1: don't take item i
                bool withoutIt = can[i - 1, s];

                // Option 2: take item i (if it fits)
                bool withIt = false;
                if (x <= s) {
                    withIt = can[i - 1, s - x];
                }

                can[i, s] = withoutIt || withIt;
            }
        }
        return can[n, target];
    }
}
```

> **Optimization (optional):** row $i$ only uses row $i-1$, so a 1D array is enough, as long as you go through $s$ **from right to left** (from $T$ down to $x$). Going left to right would let the same item be used twice in one round, which turns it into the unbounded version of exercise 5.
</details>

---

## 7. Longest Common Subsequence (1143) — Medium

**Summary:** given two strings, return the length of their longest **common subsequence**. A subsequence keeps the order of the characters but can skip some. For example, `"ace"` is a subsequence of `"abcde"`. The LCS of `"abcde"` and `"ace"` is `"ace"`, length 3.

This is the idea behind tools like `diff` and `git diff`, and DNA sequence comparison.

**Hint:** compare the **last characters** of both strings. If they're equal, they can be part of the LCS. If not, one of them has to be dropped.

<details>
<summary>Solution</summary>

**State:** $dp[i][j]$ = length of the LCS of the first $i$ characters of `text1` and the first $j$ characters of `text2`.

**Transition:**

$$
dp[i][j] =
\begin{cases}
dp[i-1][j-1] + 1 & \text{if } text1[i-1] = text2[j-1] \\
\max\big(dp[i-1][j],\; dp[i][j-1]\big) & \text{otherwise}
\end{cases}
$$

**Base cases:** $dp[0][j] = dp[i][0] = 0$ (an empty string has nothing in common with anything).

**Complexity:** $O(n \cdot m)$.

```csharp
public class Solution {
    public int LongestCommonSubsequence(string text1, string text2) {
        int n = text1.Length;
        int m = text2.Length;

        // Row 0 and column 0 stay at 0 (empty prefixes)
        int[,] dp = new int[n + 1, m + 1];

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (text1[i - 1] == text2[j - 1]) {
                    // Same last character: it's part of the LCS
                    dp[i, j] = dp[i - 1, j - 1] + 1;
                } else {
                    // Drop the last character of one of the two strings
                    dp[i, j] = Math.Max(dp[i - 1, j], dp[i, j - 1]);
                }
            }
        }
        return dp[n, m];
    }
}
```
</details>

---

## More practice

- [AtCoder Educational DP Contest](https://atcoder.jp/contests/dp): 26 classic problems (A to Z), starting from very easy ones. The "frog" from the theory is problem A.
- [CSES Problem Set](https://cses.fi/problemset/), section "Dynamic Programming".
- [USACO Guide – Introduction to DP](https://usaco.guide/gold/intro-dp): a list of problems sorted by difficulty.

## To do in future versions (ideas)

- Longest Increasing Subsequence (300).
- House Robber II (213), the circular version.
- Coin Change II (518): counting ways instead of minimizing.
- DP on trees and bitmask DP.
