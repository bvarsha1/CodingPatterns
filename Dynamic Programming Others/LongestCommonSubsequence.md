## **Longest Common Subsequence (LCS)**

#### Statement

Given two strings `S1` and `S2`, find the length of their **Longest Common Subsequence (LCS)**.

A **subsequence** is a sequence that appears in the same relative order but **not necessarily contiguous**.

**Input Format:**

* Two strings `S1` and `S2`

**Output Format:**

* Return an integer representing the **length of the longest common subsequence** between the two strings.

---

#### ✔️ Constraints

* `1 ≤ length(S1), length(S2) ≤ 1000`
* Strings consist of lowercase or uppercase English letters
* Order of characters must be preserved
* Characters do **not** need to be contiguous

---

## 🎯 Intuition

* If the last characters of both strings are the same, they **must be part of the LCS**.
* If they are different, the LCS must come from:

  * Removing the last character of `S1`, or
  * Removing the last character of `S2`
* This leads naturally to a **2D Dynamic Programming** solution.

This problem is a classic example of **DP on two sequences**.

### 🧠 Approach (Dynamic Programming)

1. Let `dp[i][j]` represent the **length of LCS** between:

   * First `i` characters of `S1`
   * First `j` characters of `S2`

2. Base case:

```
dp[0][j] = 0
dp[i][0] = 0
```

3. Transition:

```
if S1[i-1] == S2[j-1]:
    dp[i][j] = 1 + dp[i-1][j-1]
else:
    dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

4. Final answer:

```
dp[n][m]
```

where `n = length(S1)` and `m = length(S2)`.

---

## ✅ Java Solution

### Top Down DP

```java
import java.util.*;

public class Main{
  public static int longestCommonSubsequence(String str1, String str2) {
    int[][] dp = new int[str1.length()][str2.length()];
    for(int[] dpRow : dp) {
      Arrays.fill(dpRow, -1);
    }
    
    return lcsTD(str1, str2, dp, 0, 0);
  }
  
  public static int lcs(String s1, String s2, int[][] dp, int i, int j) {
    // base case 
    if(i == s1.length() || j == s2.length()) {
      return 0;
    }
    
    // dp check
    if(dp[i][j] != -1) return dp[i][j];
    
    // rec case 
    if(s1.charAt(i) == s2.charAt(j)) {
      dp[i][j] = 1 + lcsTD(s1, s2, dp, i + 1, j + 1);
    } else {
      dp[i][j] = Math.max(
        lcsTD(s1, s2, dp, i + 1, j),
        lcsTD(s1, s2, dp, i, j + 1)
      );
    }
    
    return dp[i][j];
  }
}
```

### Bottom Up DP

```java
import java.util.*;

public class LongestCommonSubsequence {

    public static int lcs(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        int[][] dp = new int[n + 1][m + 1];

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        return dp[n][m];
    }

    public static void main(String[] args) {
        System.out.println(lcs("abcde", "ace")); // Output: 3
    }
}
```

#### ⏱ Complexity

* **Time Complexity:** `O(n × m)`
* **Space Complexity:** `O(n × m)`

<br>

### Bottom Up - Space Optimized

```java
/*
Intuition:

In the classic LCS DP:

dp[i][j] depends only on:
dp[i-1][j], dp[i][j-1], dp[i-1][j-1]

So to compute row i, we only need:

- the previous row
- the current row

This allows us to optimize space from `O(n × m)` to `O(m)`.
*/

import java.util.*;

public class LCSSpaceOptimized {

    public static int lcs(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        int[] prev = new int[m + 1];
        int[] curr = new int[m + 1];

        for (int i = 1; i <= n; i++) {
            Arrays.fill(curr, 0);
            for (int j = 1; j <= m; j++) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    curr[j] = 1 + prev[j - 1];
                } else {
                    curr[j] = Math.max(prev[j], curr[j - 1]);
                }
            }
            prev = curr.clone();
        }

        return prev[m];
    }

    public static void main(String[] args) {
        System.out.println(lcs("abcde", "ace")); // Output: 3
    }
}
```

#### ⏱ Complexity

* **Time Complexity:** `O(n × m)`
* **Space Complexity:** `O(m)`