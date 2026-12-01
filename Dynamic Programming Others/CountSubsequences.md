## **Count Subsequences**

#### Statement

You are given two strings `S1` and `S2`.

Your task is to find the **number of times `S2` appears as a subsequence in `S1`**.

A **subsequence** is formed by deleting zero or more characters from a string **without changing the relative order** of the remaining characters.

---

#### ✔️ Constraints

* `1 ≤ length(S1), length(S2) ≤ 1000`
* Strings consist of English letters
* Order of characters must be preserved
* Characters do **not** need to be contiguous

---

## 🎯 Intuition

* For every character in `S1`, you have **two choices**:

  * Use it to match a character in `S2`
  * Skip it
* Whenever characters match, you can either:

  * Count subsequences that **use this match**
  * Count subsequences that **skip this character**
* This naturally leads to a **Dynamic Programming** solution.

This is a classic problem often called:

> **Distinct Subsequences**

### 🧠 Approach (Dynamic Programming)

1. Let `dp[i][j]` represent the **number of ways** the first `j` characters of `S2`
   appear as a subsequence in the first `i` characters of `S1`.

2. Base cases:

```
dp[i][0] = 1   // Empty string is a subsequence of any string
dp[0][j] = 0   // Non-empty string can't be formed from empty string
```

3. Transition:

```
if S1[i-1] == S2[j-1]:
    dp[i][j] = dp[i-1][j-1] + dp[i-1][j]
else:
    dp[i][j] = dp[i-1][j]
```

4. Final answer:

```
dp[n][m]
```

Where:

* `n = length(S1)`
* `m = length(S2)`

---

## ✅ Java Solution

```java
import java.util.*;

public class CountSubsequences {

    public static int countSubsequences(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        int[][] dp = new int[n + 1][m + 1];

        // Base case
        for (int i = 0; i <= n; i++) {
            dp[i][0] = 1;
        }

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j];
                } else {
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }

        return dp[n][m];
    }

    public static void main(String[] args) {
        System.out.println(countSubsequences("ABCABC", "ABC")); // Output: 2
    }
}
```

#### ⏱ Complexity

* **Time Complexity:** `O(n × m)`
* **Space Complexity:** `O(n × m)`
