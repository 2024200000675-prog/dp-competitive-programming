# Case Studies on Competitive Programming
### Problems and Solutions — Domain: Dynamic Programming

> **6 Problems • Multiple Approaches Each**  
> Submitted to: Ms. Nishat Anjum Lea  
> Course: Competitive Programming • June 2026

---

## Introduction

Dynamic Programming (DP) is an algorithmic technique that solves complex optimization and counting problems by breaking them into smaller overlapping subproblems and storing the results to avoid redundant computation. A problem is suited for DP if it has:

- **Optimal Substructure** — An optimal solution contains optimal solutions to its subproblems.
- **Overlapping Subproblems** — The same subproblems are encountered multiple times during recursion.

This report analyzes six standard DP problems from popular online judges. For each problem: problem statement, justification for DP, recurrence relation, multiple solution approaches (brute force → optimized DP), and a complexity comparison table.

---

## Problem Summary

| # | Problem | Platform | Difficulty | Key DP Type |
|---|---------|----------|------------|-------------|
| 1 | 0/1 Knapsack | Classic DP | Medium–Hard | Combinatorial Opt. |
| 2 | LCS | LeetCode #1143 | Medium | String DP |
| 3 | LIS | LeetCode #300 | Medium | Sequence DP |
| 4 | Edit Distance | LeetCode #72 | Hard | String DP |
| 5 | Coin Change | LeetCode #322 | Medium | Unbounded Knapsack |
| 6 | Matrix Chain Mult. | UVA #348 | Hard | Interval DP |

---

## Problem 1: 0/1 Knapsack Problem

| | |
|---|---|
| **Platform** | Classic DP / LeetCode #416 (variant) |
| **Difficulty** | Medium – Hard |
| **Type** | Combinatorial Optimization |

### Problem Statement

Given `N` items each with weight `w[i]` and value `v[i]`, and a knapsack of capacity `W`, select a subset of items to **maximize total value** without exceeding the weight limit. Each item can be taken at most once.

**Example:** `weights=[2,3,4,5]`, `values=[3,4,5,6]`, `W=8` → **Answer: 10** (pick items with weight 3 and 5)

### Why Dynamic Programming?

- **Optimal Substructure:** The best selection for capacity `W` using items `1..i` is built from optimal selections for smaller capacities.
- **Overlapping Subproblems:** The same `(item, capacity)` pairs are recomputed repeatedly in naive recursion.

> A greedy approach (highest value/weight ratio first) **fails** — e.g. with items `(w=1,v=6),(w=2,v=10),(w=3,v=12)` and `W=5`, greedy gives 16 but optimal is 22.

### Recurrence Relation

```
dp[i][w] = max value using first i items with capacity w

if weight[i] > w:  dp[i][w] = dp[i-1][w]
else:              dp[i][w] = max(dp[i-1][w],
                                  dp[i-1][w-weight[i]] + value[i])

Base: dp[0][w] = 0 for all w
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force Recursion — O(2^N)</b></summary>

Try all `2^N` subsets by making include/exclude decision for each item recursively. Exponential — only feasible for `N ≤ 20`.

```python
def knapsack_brute(weights, values, W, i=None):
    if i is None: i = len(weights) - 1
    if i < 0 or W == 0: return 0
    if weights[i] > W:
        return knapsack_brute(weights, values, W, i-1)
    exclude = knapsack_brute(weights, values, W, i-1)
    include = values[i] + knapsack_brute(weights, values, W-weights[i], i-1)
    return max(exclude, include)

print(knapsack_brute([2,3,4,5],[3,4,5,6],8))  # Output: 10
```
</details>

<details>
<summary><b>Approach 2: Top-Down DP (Memoization) — O(N×W)</b></summary>

Same recursive logic but cache each `(i, capacity)` result. Each unique state is solved exactly once.

```python
def knapsack_memo(weights, values, W):
    n, memo = len(weights), {}
    def solve(i, cap):
        if i < 0 or cap == 0: return 0
        if (i, cap) in memo: return memo[(i, cap)]
        if weights[i] > cap:
            result = solve(i-1, cap)
        else:
            result = max(solve(i-1, cap),
                         values[i] + solve(i-1, cap-weights[i]))
        memo[(i, cap)] = result
        return result
    return solve(n-1, W)

print(knapsack_memo([2,3,4,5],[3,4,5,6],8))  # Output: 10
```
</details>

<details>
<summary><b>Approach 3: Bottom-Up DP (2D Tabulation) — O(N×W)</b></summary>

Build a `(N+1)×(W+1)` table iteratively. No recursion, no stack overflow risk.

```python
def knapsack_2d(weights, values, W):
    n = len(weights)
    dp = [[0]*(W+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for w in range(W+1):
            if weights[i-1] > w:
                dp[i][w] = dp[i-1][w]
            else:
                dp[i][w] = max(dp[i-1][w],
                    dp[i-1][w-weights[i-1]] + values[i-1])
    return dp[n][W]

print(knapsack_2d([2,3,4,5],[3,4,5,6],8))  # Output: 10
```
</details>

<details>
<summary><b>Approach 4: Space-Optimised 1D DP ✅ Recommended — O(W) space</b></summary>

Since row `i` only depends on row `i-1`, compress to a single 1D array. Iterate capacities **right to left** to enforce the 0/1 constraint.

```python
def knapsack_1d(weights, values, W):
    dp = [0] * (W+1)
    for i in range(len(weights)):
        for w in range(W, weights[i]-1, -1):  # reverse!
            dp[w] = max(dp[w], dp[w-weights[i]] + values[i])
    return dp[W]

print(knapsack_1d([2,3,4,5],[3,4,5,6],8))  # Output: 10
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(2^N) | O(N) | Only for tiny inputs |
| Memoization | O(N×W) | O(N×W)+stack | Intuitive, interview-friendly |
| 2D Tabulation | O(N×W) | O(N×W) | Easy to trace and debug |
| **1D DP (Best)** | **O(N×W)** | **O(W)** | ✅ Recommended for production |

---

## Problem 2: Longest Common Subsequence (LCS)

| | |
|---|---|
| **Platform** | [LeetCode #1143](https://leetcode.com/problems/longest-common-subsequence/) |
| **Difficulty** | Medium |
| **Type** | String DP |

### Problem Statement

Given two strings `text1` and `text2`, find the length of their **longest common subsequence** — a sequence that appears in both strings in the same relative order, but not necessarily contiguously.

**Example:** `text1='ABCBDAB'`, `text2='BDCAB'` → LCS=`'BCAB'`, **length=4**

### Why Dynamic Programming?

- **Optimal Substructure:** LCS of two strings can be broken into smaller subproblems on their prefixes.
- **Overlapping Subproblems:** The same prefix pairs `(i,j)` are repeatedly computed in naive recursion.

### Recurrence Relation

```
dp[i][j] = LCS length of text1[0..i-1] and text2[0..j-1]

if text1[i-1] == text2[j-1]:  dp[i][j] = dp[i-1][j-1] + 1
else:                          dp[i][j] = max(dp[i-1][j], dp[i][j-1])

Base: dp[i][0] = dp[0][j] = 0
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force — O(2^M × N)</b></summary>

Generate all subsequences of `text1`, check which appear in `text2`, return the longest.

```python
def lcs_brute(s1, s2):
    best = ''
    for mask in range(1 << len(s1)):
        subseq = ''.join(s1[i] for i in range(len(s1)) if mask & (1<<i))
        j = 0
        for ch in s2:
            if j < len(subseq) and ch == subseq[j]: j += 1
        if j == len(subseq) and len(subseq) > len(best):
            best = subseq
    return len(best)

print(lcs_brute('ABCBDAB','BDCAB'))  # Output: 4
```
</details>

<details>
<summary><b>Approach 2: Top-Down DP (Memoization) — O(M×N)</b></summary>

```python
def lcs_memo(text1, text2):
    memo = {}
    def solve(i, j):
        if i == 0 or j == 0: return 0
        if (i,j) in memo: return memo[(i,j)]
        if text1[i-1] == text2[j-1]:
            memo[(i,j)] = 1 + solve(i-1, j-1)
        else:
            memo[(i,j)] = max(solve(i-1,j), solve(i,j-1))
        return memo[(i,j)]
    return solve(len(text1), len(text2))

print(lcs_memo('ABCBDAB','BDCAB'))  # Output: 4
```
</details>

<details>
<summary><b>Approach 3: Bottom-Up DP (2D Tabulation) — O(M×N)</b></summary>

```python
def lcs_2d(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(1, m+1):
        for j in range(1, n+1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]

print(lcs_2d('ABCBDAB','BDCAB'))  # Output: 4
```
</details>

<details>
<summary><b>Approach 4: Space-Optimised (Two Rolling Rows) ✅ Recommended — O(N) space</b></summary>

```python
def lcs_optimised(text1, text2):
    m, n = len(text1), len(text2)
    prev = [0] * (n+1)
    for i in range(1, m+1):
        curr = [0] * (n+1)
        for j in range(1, n+1):
            if text1[i-1] == text2[j-1]:
                curr[j] = prev[j-1] + 1
            else:
                curr[j] = max(prev[j], curr[j-1])
        prev = curr
    return prev[n]

print(lcs_optimised('ABCBDAB','BDCAB'))  # Output: 4
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(2^M × N) | O(M) | Completely infeasible |
| Memoization | O(M×N) | O(M×N)+stack | Good for understanding |
| 2D Tabulation | O(M×N) | O(M×N) | Clean iterative solution |
| **Two-Row DP (Best)** | **O(M×N)** | **O(N)** | ✅ Recommended |

---

## Problem 3: Longest Increasing Subsequence (LIS)

| | |
|---|---|
| **Platform** | [LeetCode #300](https://leetcode.com/problems/longest-increasing-subsequence/) |
| **Difficulty** | Medium |
| **Type** | Array / Sequence DP |

### Problem Statement

Given an integer array `nums`, return the length of the **longest strictly increasing subsequence**.

**Example:** `nums=[10,9,2,5,3,7,101,18]` → LIS=`[2,3,7,101]`, **length=4**

### Why Dynamic Programming?

- **Optimal Substructure:** `dp[i]` (LIS ending at index `i`) depends on all `dp[j]` for `j<i` where `nums[j]<nums[i]`.
- **Overlapping Subproblems:** The same index `i` is revisited from many parent states.
- An advanced O(N log N) approach uses **patience sorting** with binary search.

### Recurrence Relation

```
dp[i] = length of LIS ending at index i

dp[i] = 1 + max(dp[j])  for all j < i where nums[j] < nums[i]
dp[i] = 1               if no such j exists

Answer = max(dp[i]) for all i
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force — O(2^N)</b></summary>

```python
def lis_brute(nums):
    n, best = len(nums), 1
    for mask in range(1, 1<<n):
        subseq = [nums[i] for i in range(n) if mask & (1<<i)]
        if all(subseq[i]<subseq[i+1] for i in range(len(subseq)-1)):
            best = max(best, len(subseq))
    return best

print(lis_brute([10,9,2,5,3,7,101,18]))  # Output: 4
```
</details>

<details>
<summary><b>Approach 2: O(N²) DP Tabulation</b></summary>

```python
def lis_dp(nums):
    n = len(nums)
    dp = [1] * n
    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j]+1)
    return max(dp)

print(lis_dp([10,9,2,5,3,7,101,18]))  # Output: 4
```
</details>

<details>
<summary><b>Approach 3: Patience Sorting + Binary Search ✅ Recommended — O(N log N)</b></summary>

Maintain a `tails` array where `tails[k]` = smallest tail of all increasing subsequences of length `k+1`. Binary search for each number's position.

```python
import bisect

def lis_optimised(nums):
    tails = []
    for num in nums:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)   # extend LIS
        else:
            tails[pos] = num    # replace to keep tail small
    return len(tails)

print(lis_optimised([10,9,2,5,3,7,101,18]))  # Output: 4
# tails progression: [10]->[9]->[2]->[2,5]->[2,3]->[2,3,7]->[2,3,7,101]->[2,3,7,18]
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(2^N) | O(N) | Only for tiny arrays |
| O(N²) DP | O(N²) | O(N) | Standard interview solution |
| **Patience Sort (Best)** | **O(N log N)** | **O(N)** | ✅ Optimal — recommended |

---

## Problem 4: Edit Distance (Levenshtein Distance)

| | |
|---|---|
| **Platform** | [LeetCode #72](https://leetcode.com/problems/edit-distance/) |
| **Difficulty** | Hard |
| **Type** | String DP |

### Problem Statement

Given two strings `word1` and `word2`, find the **minimum number of single-character operations** (insert, delete, or substitute) to transform `word1` into `word2`.

**Example:** `word1='horse'`, `word2='ros'` → **3 operations**: `horse→rorse→rose→ros`

### Why Dynamic Programming?

Transforming prefix `word1[0..i-1]` into `word2[0..j-1]` depends optimally on three smaller subproblems — insert `(i,j-1)`, delete `(i-1,j)`, substitute `(i-1,j-1)`. The same prefix pairs are revisited repeatedly. Fundamental in spell-checkers, DNA alignment, and NLP.

### Recurrence Relation

```
dp[i][j] = min edits to convert word1[0..i-1] to word2[0..j-1]

Base: dp[i][0] = i  (delete i chars),  dp[0][j] = j  (insert j chars)

if word1[i-1] == word2[j-1]:  dp[i][j] = dp[i-1][j-1]       (no op)
else:                          dp[i][j] = 1 + min(dp[i-1][j],  # delete
                                                   dp[i][j-1],  # insert
                                                   dp[i-1][j-1]) # substitute
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force Recursion — O(3^(M+N))</b></summary>

```python
def edit_brute(w1, w2, i=None, j=None):
    if i is None: i, j = len(w1), len(w2)
    if i == 0: return j
    if j == 0: return i
    if w1[i-1] == w2[j-1]:
        return edit_brute(w1, w2, i-1, j-1)
    return 1 + min(
        edit_brute(w1, w2, i-1, j),    # delete
        edit_brute(w1, w2, i, j-1),    # insert
        edit_brute(w1, w2, i-1, j-1)   # substitute
    )

print(edit_brute('horse','ros'))  # Output: 3
```
</details>

<details>
<summary><b>Approach 2: Top-Down DP (Memoization) — O(M×N)</b></summary>

```python
def edit_memo(word1, word2):
    memo = {}
    def solve(i, j):
        if i == 0: return j
        if j == 0: return i
        if (i,j) in memo: return memo[(i,j)]
        if word1[i-1] == word2[j-1]:
            memo[(i,j)] = solve(i-1, j-1)
        else:
            memo[(i,j)] = 1 + min(solve(i-1,j),
                                   solve(i,j-1),
                                   solve(i-1,j-1))
        return memo[(i,j)]
    return solve(len(word1), len(word2))

print(edit_memo('horse','ros'))  # Output: 3
```
</details>

<details>
<summary><b>Approach 3: Bottom-Up DP (2D Tabulation) — O(M×N)</b></summary>

```python
def edit_2d(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0] = i
    for j in range(n+1): dp[0][j] = j
    for i in range(1, m+1):
        for j in range(1, n+1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1+min(dp[i-1][j],dp[i][j-1],dp[i-1][j-1])
    return dp[m][n]

print(edit_2d('horse','ros'))  # Output: 3
```
</details>

<details>
<summary><b>Approach 4: Space-Optimised (Two Rolling Rows) ✅ Recommended — O(N) space</b></summary>

```python
def edit_optimised(word1, word2):
    m, n = len(word1), len(word2)
    prev = list(range(n+1))
    for i in range(1, m+1):
        curr = [i] + [0]*n
        for j in range(1, n+1):
            if word1[i-1] == word2[j-1]:
                curr[j] = prev[j-1]
            else:
                curr[j] = 1 + min(prev[j], curr[j-1], prev[j-1])
        prev = curr
    return prev[n]

print(edit_optimised('horse','ros'))  # Output: 3
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(3^(M+N)) | O(M+N) | Completely impractical |
| Memoization | O(M×N) | O(M×N)+stack | Intuitive top-down |
| 2D Tabulation | O(M×N) | O(M×N) | Standard solution |
| **Two-Row DP (Best)** | **O(M×N)** | **O(N)** | ✅ Recommended |

---

## Problem 5: Coin Change (Minimum Coins)

| | |
|---|---|
| **Platform** | [LeetCode #322](https://leetcode.com/problems/coin-change/) |
| **Difficulty** | Medium |
| **Type** | Unbounded Knapsack / DP |

### Problem Statement

Given an array of coin denominations and a target amount, find the **minimum number of coins** to make up that exact amount. Each denomination can be used unlimited times. Return `-1` if impossible.

**Example:** `coins=[1,5,6,9]`, `amount=11` → **2 coins** (5+6)  
**Example:** `coins=[2]`, `amount=3` → **-1**

### Why Dynamic Programming?

- **Optimal Substructure:** `dp[a]` depends optimally on `dp[a-coin]` for each valid coin.
- **Overlapping Subproblems:** Every sub-amount from 0 to target is computed repeatedly in naive recursion.

> Greedy fails: for `coins=[1,3,4]` and `amount=6`, greedy picks `4+1+1=3` coins but DP finds `3+3=2` coins.

### Recurrence Relation

```
dp[0] = 0
dp[a] = infinity  for a > 0 (initially)

For each amount a from 1 to target:
    For each coin c:
        if c <= a:  dp[a] = min(dp[a], dp[a-c] + 1)
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force Recursion — O(S^N)</b></summary>

```python
def coin_brute(coins, amount):
    if amount == 0: return 0
    if amount < 0: return float('inf')
    best = float('inf')
    for c in coins:
        res = coin_brute(coins, amount - c)
        if res != float('inf'):
            best = min(best, res + 1)
    return best

res = coin_brute([1,5,6,9], 11)
print(res if res != float('inf') else -1)  # Output: 2
```
</details>

<details>
<summary><b>Approach 2: Top-Down DP (Memoization) — O(A×|coins|)</b></summary>

```python
def coin_memo(coins, amount):
    memo = {}
    def solve(amt):
        if amt == 0: return 0
        if amt < 0: return float('inf')
        if amt in memo: return memo[amt]
        memo[amt] = min(solve(amt-c)+1 for c in coins)
        return memo[amt]
    res = solve(amount)
    return res if res != float('inf') else -1

print(coin_memo([1,5,6,9], 11))  # Output: 2
```
</details>

<details>
<summary><b>Approach 3: Bottom-Up DP ✅ Recommended — O(A×|coins|)</b></summary>

```python
def coin_dp(coins, amount):
    dp = [float('inf')] * (amount+1)
    dp[0] = 0
    for a in range(1, amount+1):
        for c in coins:
            if c <= a and dp[a-c]+1 < dp[a]:
                dp[a] = dp[a-c] + 1
    return dp[amount] if dp[amount] != float('inf') else -1

print(coin_dp([1,5,6,9], 11))  # Output: 2
print(coin_dp([2], 3))          # Output: -1
```
</details>

<details>
<summary><b>Approach 4: BFS (Shortest Path) — O(A×|coins|)</b></summary>

Model as a graph where nodes are amounts and coins are edges. BFS from 0 finds the minimum-depth path to target.

```python
from collections import deque

def coin_bfs(coins, amount):
    if amount == 0: return 0
    visited = {0}
    queue = deque([(0, 0)])  # (current_amount, coins_used)
    while queue:
        curr, steps = queue.popleft()
        for c in coins:
            nxt = curr + c
            if nxt == amount: return steps + 1
            if nxt < amount and nxt not in visited:
                visited.add(nxt)
                queue.append((nxt, steps+1))
    return -1

print(coin_bfs([1,5,6,9], 11))  # Output: 2
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(S^N) | O(N) | Exponential — infeasible |
| Memoization | O(A×\|coins\|) | O(A)+stack | Good top-down approach |
| **Bottom-Up DP (Best)** | **O(A×\|coins\|)** | **O(A)** | ✅ Optimal — recommended |
| BFS | O(A×\|coins\|) | O(A) | Intuitive graph model |

---

## Problem 6: Matrix Chain Multiplication

| | |
|---|---|
| **Platform** | Classic DP / [UVA #348](https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&page=show_problem&problem=284) |
| **Difficulty** | Hard |
| **Type** | Interval DP |

### Problem Statement

Given a sequence of `N` matrices with compatible dimensions, find the **optimal parenthesization** that minimizes total scalar multiplications.

**Example:** `dims=[30,35,15,5,10,20,25]` → **minimum cost = 15125**

### Why Dynamic Programming?

- The number of parenthesizations grows as the Catalan number `C(N-1)` — exponential.
- **Optimal Substructure:** Optimal cost for `A[i..j]` depends on optimal costs for `A[i..k]` and `A[k+1..j]`.
- **Overlapping Subproblems:** The same subchains `A[i..j]` appear in many larger chains.

### Recurrence Relation

```
dp[i][j] = min scalar multiplications to compute A[i] × ... × A[j]

dp[i][i] = 0  (single matrix, no multiplication)

dp[i][j] = min over k in [i, j-1] of:
           dp[i][k] + dp[k+1][j] + dims[i] * dims[k+1] * dims[j+1]
```

### Approaches

<details>
<summary><b>Approach 1: Brute Force — O(Catalan(N))</b></summary>

```python
def mcm_brute(dims, i, j):
    if i == j: return 0
    best = float('inf')
    for k in range(i, j):
        cost = (mcm_brute(dims, i, k) +
                mcm_brute(dims, k+1, j) +
                dims[i] * dims[k+1] * dims[j+1])
        best = min(best, cost)
    return best

dims = [30,35,15,5,10,20,25]
n = len(dims)-1
print(mcm_brute(dims, 0, n-1))  # Output: 15125
```
</details>

<details>
<summary><b>Approach 2: Top-Down DP (Memoization) — O(N³)</b></summary>

```python
def mcm_memo(dims):
    n, memo = len(dims)-1, {}
    def solve(i, j):
        if i == j: return 0
        if (i,j) in memo: return memo[(i,j)]
        best = float('inf')
        for k in range(i, j):
            cost = solve(i,k) + solve(k+1,j) + dims[i]*dims[k+1]*dims[j+1]
            best = min(best, cost)
        memo[(i,j)] = best
        return best
    return solve(0, n-1)

print(mcm_memo([30,35,15,5,10,20,25]))  # Output: 15125
```
</details>

<details>
<summary><b>Approach 3: Bottom-Up Interval DP ✅ Recommended — O(N³)</b></summary>

Fill the DP table by increasing chain length `l`. For each chain length, compute all possible starting positions `i`. Purely iterative.

```python
def mcm_dp(dims):
    n = len(dims) - 1
    dp = [[0]*n for _ in range(n)]
    for l in range(2, n+1):        # length of chain
        for i in range(n-l+1):     # start index
            j = i + l - 1          # end index
            dp[i][j] = float('inf')
            for k in range(i, j):  # split point
                cost = (dp[i][k] + dp[k+1][j] +
                        dims[i] * dims[k+1] * dims[j+1])
                dp[i][j] = min(dp[i][j], cost)
    return dp[0][n-1]

print(mcm_dp([30,35,15,5,10,20,25]))  # Output: 15125
```
</details>

### Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute Force | O(Catalan(N)) | O(N) | Exponential — impractical |
| Memoization | O(N³) | O(N²)+stack | Top-down, clean recursion |
| **Interval DP (Best)** | **O(N³)** | **O(N²)** | ✅ Optimal — recommended |

---

## Conclusion

This report examined six classic Dynamic Programming problems:

| DP Category | Problems | Key Insight |
|---|---|---|
| **String DP** | LCS, Edit Distance | 2D table with two-row space optimization |
| **Sequence DP** | LIS | O(N log N) beats O(N²) via binary search |
| **Knapsack DP** | 0/1 Knapsack, Coin Change | Same framework, different item-use constraints |
| **Interval DP** | Matrix Chain | Fill table by increasing chain length, not row-by-row |

The core lesson across all six problems is identical:
1. Identify **overlapping subproblems**
2. Define a clear **recurrence relation**
3. Choose between **top-down memoization** or **bottom-up tabulation**
4. Apply **space optimization** where row dependencies allow

These skills generalize directly to hundreds of algorithmic problems in competitive programming.

---

*Course: Competitive Programming • Submitted to: Ms. Nishat Anjum Lea • June 2026*
