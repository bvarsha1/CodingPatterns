# BINARY SEARCH

## 1. The Right-Exclusive Template `[low, high)`

### Best Used For

* Finding **boundaries**, **insertion points**, or **cut-offs** in sorted data.
* **Counting** how many elements match a condition (especially when duplicate values exist).
* The final value of `low` tells you the index of the **first failure**, which is mathematically equal to the total count of passing elements.

### The Mechanism

### Code Blueprint (Counting/Boundary Tracking)

```java
public int countElementsLessThanOrEqual(int[] arr, int target) {
    // 1. 'high' starts out of bounds intentionally (virtual boundary)
    int low = 0;
    int high = arr.length; 

    // 2. Loop stops immediately when low and high meet
    while (low < high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] <= target) {
            // Success condition: push past 'mid' to look for more matches on the right
            low = mid + 1; 
        } else {
            // Failure condition: 'mid' becomes our new exclusive right boundary
            high = mid; 
        }
    }
    // At termination, 'low' stands exactly on the first failure index (the total count)
    return low; 
}

```

---

## 2. The Fully-Inclusive Template `[low, high]`

### Best Used For

* Standard **target-value hunts** (e.g., *"Find the index of the number 42"*).
* Situations where you expect a distinct, specific element, and you want to stop and exit the moment you touch it.

### The Mechanism

### Code Blueprint (Target Value Hunt)

```java
public int findTargetIndex(int[] arr, int target) {
    // 1. Both pointers start at REAL, valid indices inside the array
    int low = 0;
    int high = arr.length - 1; 

    // 2. Loop runs even if pointers point to the exact same remaining element
    while (low <= high) {
        int mid = low + (high - low) / 2;

        // Success condition: Found the exact item! Exit early.
        if (arr[mid] == target) {
            return mid; 
        }

        if (arr[mid] < target) {
            low = mid + 1;  // Target is right, discard mid entirely
        } else {
            high = mid - 1; // Target is left, discard mid entirely
        }
    }
    // Loop ended without finding a match
    return -1; 
}

```

---

## Final Comparison Cheat Sheet

| Metric / Property | Right-Exclusive Template `[low, high)` | Fully-Inclusive Template `[low, high]` |
| --- | --- | --- |
| **Core Goal** | Track **where** a condition flips (Boundaries / Counts) | Find an **exact** value index |
| **Loop Condition** | `while (low < high)` | `while (low <= high)` |
| **Initial `high` value** | `arr.length` *(Virtual Boundary)* | `arr.length - 1` *(Real Element)* |
| **When moving Left** | `high = mid` | `high = mid - 1` |
| **When moving Right** | `low = mid + 1` | `low = mid + 1` |
| **Duplicate Elements Behavior** | Sweeps past duplicates to capture the entire cluster block boundary | Stumbles into the first duplicate it touches and stops immediately |
| **What it yields at termination** | Index of the **first failure** (Total success count) | Nothing (`-1`), because the target was not found |