## Pattern Profile: The Dynamic Range-Tracking Pattern

### When to Use

Use this pattern when you encounter a sequence (string/array) involving a variable that fluctuates based on multiple **choices** or **wildcards** (e.g., a `*` that can be `(`, `)`, or empty), and you need to find out if a specific target state (like a net-zero balance) is achievable.

### The Core Intuition

Instead of guessing a choice and backtracking when it fails (which leads to exponential $\mathcal{O}(3^N)$ or $\mathcal{O}(2^N)$ time), you track **all valid realities simultaneously**. Because choices modify the state incrementally ($\pm 1$), the set of all possible states will always form a continuous, unbroken range of integers. You only need to track the absolute boundaries of this range: `minOpen` (the absolute floor) and `maxOpen` (the absolute ceiling).

<br>

## Pattern Breakdown

### LeetCode 678: Valid Parenthesis String

### 1. Clarify & Reduce

* **Input Elements:** `(`, `)`, and `*`.
* **The Constraint:** A string is valid if brackets close in the correct positional order and balance out to exactly $0$ open brackets at the end.
* **The Challenge:** `*` can split your logic into 3 branches.

### 2. Invariant Identification

As we scan left-to-right, we maintain the range `[minOpen, maxOpen]`:

1. **`maxOpen`** represents the maximum possible open brackets if we greedily treat every `*` as `(`.
2. **`minOpen`** represents the minimum possible open brackets if we greedily treat every `*` as `)`.

#### Critical Boundary Checks (The Invariants)

* **Immediate Failure:** If `maxOpen < 0` at any point, it means even in our most optimistic universe where every single star was an open bracket, the closed brackets completely overwhelmed the string. It is physically impossible to save it. Return `false`.
* **Floor Adjustment:** If `minOpen < 0`, it just means we were too aggressive in assuming stars were `)`. Since stars can safely act as empty strings instead, we simply clip the floor back up to `0` (`minOpen = Math.max(0, minOpen)`).
* **Final Success Criteria:** At the very end of the string, if `0` lies within our valid range (`minOpen == 0`), it means at least one structural universe balanced out perfectly.

<br>

### 3. Trace Example: `"(*))"`

Let's watch how the range expands and contracts dynamically across the timeline:

```
Character:      (            * )            )
            
  Max (Top)     1 ---------> 2 ---------> 1 ---------> 0  (Valid End!)
               /            /            /            /
              /            /            /            /
  Min (Base)  1 ---------> 0 ---------> 0 ---------> 0  
                                   (Clipped from -1)

```

1. **`(`** $\rightarrow$ Both must increment: `minOpen = 1`, `maxOpen = 1`.
2. **`*`** $\rightarrow$ Max path takes `(`, Min path takes `)`: `minOpen = 0`, `maxOpen = 2`.
3. **`)`** $\rightarrow$ Both must decrement: `minOpen = -1` (clips to `0`), `maxOpen = 1`.
4. **`)`** $\rightarrow$ Both must decrement: `minOpen = -1` (clips to `0`), `maxOpen = 0`.
5. **End of String:** `minOpen == 0`. Return `true`.

<br>

## Clean Java Implementation

This algorithm processes the string in a single pass with optimal efficiency.

```java
public class Solution {
    public boolean checkValidString(String s) {
        // Track the lowest and highest possible number of open brackets
        int minOpen = 0;
        int maxOpen = 0;
        
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            
            if (ch == '(') {
                minOpen++;
                maxOpen++;
            } else if (ch == ')') {
                minOpen--;
                maxOpen--;
            } else if (ch == '*') {
                // If it's a star, it could be '(' (increases maxOpen)
                // or it could be ')' (decreases minOpen)
                minOpen--;
                maxOpen++;
            }
            
            // Invariant 1: Even with maximum help from stars, 
            // we have too many closed brackets at this spot.
            if (maxOpen < 0) {
                return false;
            }
            
            // Invariant 2: minOpen cannot stay negative. If it drops below 0, 
            // we just convert those excess aggressive ')' stars into empty strings instead.
            if (minOpen < 0) {
                minOpen = 0;
            }
        }
        
        // If the minimum possible open brackets is 0, then a valid path exists.
        return minOpen == 0;
    }
}

```

<br>

## Complexity Profile

| Metric | Complexity | Explanation |
| --- | --- | --- |
| **Time Complexity** | $\mathcal{O}(N)$ | We iterate through the string of length $N$ exactly once. Each step performs simple $\mathcal{O}(1)$ primitive math operations. |
| **Space Complexity** | $\mathcal{O}(1)$ | We do not store branches, stacks, or string arrays. We only maintain two primitive integer markers (`minOpen` and `maxOpen`). |