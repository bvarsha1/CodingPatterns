## **Wine Selling Problem**

#### Statement

You are given a collection of `N` wines placed on a shelf in a fixed order.
The price of the `i`-th wine is `p[i]`.

Each year, the value of a wine increases.
If a wine with original price `p[i]` is sold in year `y`, its selling price becomes: `y × p[i]`

You want to sell **all the wines**, subject to the following rules:

* You can sell **exactly one wine per year**
* You can sell **only the leftmost or the rightmost wine**
* The order of wines **cannot be changed**

Your task is to find the **maximum profit** that can be obtained by selling the wines in an optimal order.

---

#### ✔️ Constraints

* `1 ≤ N ≤ 1000`
* `1 ≤ p[i] ≤ 1000`
* Exactly one wine is sold per year
* Only the **leftmost or rightmost** wine can be sold
* All wines must be sold

---

## 🎯 Intuition

* Since wine prices increase every year, it is beneficial to:

  * Sell **cheaper wines earlier**
  * Save **more expensive wines for later years**
* At every step, you have **two choices**:

  * Sell the left wine
  * Sell the right wine
* Greedy does **not** work because a locally optimal choice may block a better future profit.

This leads to a **Dynamic Programming with intervals** problem.

### 🧠 Approach (Dynamic Programming)

1. Let `dp[l][r]` represent the **maximum profit** obtainable by selling wines from index `l` to `r` (inclusive).
2. The current year is determined by how many wines have already been sold:

```
year = N - (r - l)
```

3. Base case:

```
dp[l][r] = 0  if l > r
```

4. Transition:

```
dp[l][r] = max(
    p[l] * year + dp[l + 1][r],
    p[r] * year + dp[l][r - 1]
)
```

5. Final answer:

```
dp[0][N - 1]
```

---

## ✅ Java Solution

```java
import java.util.*;

public class WineSelling {

    public static int maxProfit(int[] p) {
        int n = p.length;

        int[][] dp = new int[n][n];
        for(int i = n - 1; i >= 0; i--) {
            for(int j = i; j < n; j++) {
                if(i == j) {
                    dp[i][i] = n * p[i];
                }
                else if(i < j) {
                    int y = n - (j - i);
                    dp[i][j] = Math.max(
                                    y * p[i] + dp[i + 1][j],
                                    y * p[j] + dp[i][j - 1]
                    );
                }
            }
        }

        return dp[0][n - 1];
    }

    public static void main(String[] args) {
        int[] p = {2, 4, 6, 2, 5};
        System.out.println(maxProfit(p)); // Output: 64
    }
}
```

#### ⏱ Complexity

* **Time Complexity:** `O(N²)`
* **Space Complexity:** `O(N²)`
