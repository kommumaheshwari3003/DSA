# 📘 Variable Size Sliding Window

---

# ✅ Introduction

Unlike Fixed Size Sliding Window, the size of the window is **not given**.

The window keeps expanding and shrinking until it satisfies a condition.

Examples of conditions:

- Sum >= Target
- At most K distinct elements
- No repeating characters
- At most K zeros
- Exactly K odd numbers

The window size is determined automatically while solving the problem.

---

# ✅ Mind Map (ASCII)

```text
VARIABLE SLIDING WINDOW
│
├── Window Size
│      └── Not Fixed
│
├── Two Pointers
│      ├── Left
│      └── Right
│
├── Operations
│      ├── Expand
│      ├── Check Condition
│      ├── Shrink
│      └── Update Answer
│
└── Complexity
       └── O(n)
```

---

# ✅ Definition

A Variable Size Sliding Window is a technique where the window size changes dynamically based on a condition.

Instead of maintaining a fixed window length, we maintain a **valid window**.

---

# ✅ Real-life Analogy

Imagine holding a rubber band.

You stretch it until it becomes too large.

Then you shrink it.

Then stretch it again.

The rubber band keeps changing its size.

This is exactly how a Variable Sliding Window works.

---

# ✅ Why Variable Sliding Window?

Sometimes the problem does **not** tell us the window size.

Instead it gives a condition like

- At most K distinct numbers
- Sum ≥ Target
- No duplicate characters

So we keep adjusting the window until the condition becomes valid.

---

# ✅ Characteristics

- Window size is NOT fixed.
- Uses two pointers.
- Window expands and shrinks.
- Right pointer always moves forward.
- Left pointer moves only when needed.
- Every element enters and leaves the window only once.

---

# ✅ Operations

1. Expand the window by moving right.
2. Add the current element.
3. Check if the window is valid.
4. If invalid, shrink from the left.
5. Once valid, update the answer.
6. Continue until the end.

---

# ✅ Visual Diagram

```
Expand

[2]

↓

[2 3]

↓

[2 3 1]

↓

[2 3 1 2]

Condition becomes invalid

↓

Shrink

[3 1 2]

↓

Expand Again

[3 1 2 4]

↓

Shrink Again
```

---

# ✅ Applications

- Longest Substring Without Repeating Characters
- Fruit Into Baskets
- Minimum Window Substring
- Max Consecutive Ones III
- Longest Repeating Character Replacement
- Count Nice Subarrays

---

# ✅ Intuition

Unlike Fixed Window,

we don't know how big the answer is.

So,

keep expanding the window.

If it becomes invalid,

keep shrinking until it becomes valid again.

The answer always comes from a valid window.

---

# ✅ Universal Algorithm

```
left = 0

for(right = 0 → n-1)

    Add current element

    while(window becomes invalid)

        Remove left element

        left++

    Update Answer
```

---

# ✅ Universal Java Template

```java
int left = 0;
int answer = 0;

for (int right = 0; right < n; right++) {

    // Expand
    add(nums[right]);

    // Shrink while invalid
    while (window is invalid) {

        remove(nums[left]);
        left++;
    }

    // Valid window
    answer = Math.max(answer, right - left + 1);
}
```

---

# ✅ Fixed vs Variable

| Fixed Sliding Window | Variable Sliding Window |
|----------------------|-------------------------|
| Window size is given | Window size is unknown |
| Remove one, Add one | Expand and Shrink |
| Size never changes | Size changes continuously |
| Used when k is fixed | Used when condition is given |

---

# ✅ How to Identify Variable Sliding Window?

If the problem contains words like

- Longest
- Smallest
- Maximum Length
- Minimum Length
- At Most K
- At Least K
- Exactly K
- Distinct
- Unique
- No Repeating
- Target Sum

Think

```
Variable Sliding Window
```

---

# ✅ Common Data Structures

Depending on the problem

- HashMap
- HashSet
- Frequency Array
- Counter Variable

---

# ✅ Common Patterns

### Pattern 1

Longest Valid Window

```
answer = Math.max(answer, windowLength)
```

Examples

- Longest Substring Without Repeating Characters
- Fruit Into Baskets

---

### Pattern 2

Minimum Valid Window

```
answer = Math.min(answer, windowLength)
```

Example

- Minimum Window Substring

---

### Pattern 3

Count Valid Windows

Example

- Count Nice Subarrays

---

# ✅ Key Points to Remember

✔ Right pointer only moves forward.

✔ Left pointer never moves backward.

✔ Expand first.

✔ Shrink only when the condition becomes invalid.

✔ Update answer only when the window is valid.

✔ Every element enters and leaves the window once.

Therefore,

Time Complexity = O(n)

---

# ✅ Time & Space Complexity

| Complexity | Value |
|------------|--------|
| Time | **O(n)** |
| Space | Depends on the data structure (HashMap/HashSet/etc.) |

---

# ⭐ Pattern Recognition Tip

If the problem asks

- Longest...
- Smallest...
- At Most...
- Exactly...
- Distinct...
- Unique...

don't look for a window size.

Look for a **window condition**.

If the condition decides when to shrink,

it is almost certainly a **Variable Size Sliding Window** problem.