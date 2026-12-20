# 📘 1052. Grumpy Bookstore Owner

---

# ✅ Introduction

A bookstore owner has customers entering every minute.

- `customers[i]` = Number of customers entering at minute `i`
- `grumpy[i]`
  - `0` → Owner is **not grumpy** (customers are satisfied)
  - `1` → Owner is **grumpy** (customers leave unsatisfied)

The owner can use a secret technique for exactly **minutes** consecutive minutes to avoid being grumpy.

Return the **maximum number of satisfied customers**.

---

# ✅ Mind Map (ASCII)

```text
GRUMPY BOOKSTORE OWNER
│
├── Input
│     ├── customers[]
│     ├── grumpy[]
│     └── minutes
│
├── Goal
│     ├── Already satisfied customers
│     ├── Find best window of size = minutes
│     └── Maximize satisfied customers
│
├── Sliding Window
│     └── Maximum Extra Customers
│
└── Complexity
      └── O(n)
```

---

# ✅ Definition

The owner can become calm for **exactly `minutes` consecutive minutes**.

During those minutes,

- Every customer becomes satisfied.

Find the maximum number of satisfied customers possible.

---

# ✅ Real-life Analogy

Imagine a teacher who gets angry while teaching.

Students attending during angry minutes don't understand the lesson.

The teacher has one **magic potion** that keeps them calm for exactly **k minutes**.

Use the potion during the best interval so that the **maximum number of students** understand the lesson.

---

# ✅ Why Sliding Window?

The secret technique must be used for **exactly `minutes` consecutive minutes**.

Since the window size is fixed,

we use a **Fixed Size Sliding Window** to find the interval that gives the **maximum extra satisfied customers**.

---

# ✅ Characteristics

- Fixed Size Sliding Window
- Running Sum
- Base Value + Gain Window
- Window Size = `minutes`

---

# ✅ Operations

1. Count customers already satisfied (`grumpy == 0`).
2. Compute extra satisfied customers in the first window.
3. Slide the window.
4. Update maximum extra customers.
5. Return

```
Already Satisfied + Maximum Extra
```

---

# ✅ Visual Diagram

Example

```
customers = [1,0,1,2,1,1,7,5]

grumpy    = [0,1,0,1,0,1,0,1]

minutes = 3
```

Already satisfied

```
Minute 0 → 1

Minute 2 → 1

Minute 4 → 1

Minute 6 → 7

Total = 10
```

Possible gain windows

```
Window [0..2]

Extra = 0
```

↓

```
Window [1..3]

Extra = 2
```

↓

```
Window [2..4]

Extra = 2
```

↓

```
Window [3..5]

Extra = 3
```

↓

```
Window [4..6]

Extra = 1
```

↓

```
Window [5..7]

Extra = 6
```

Maximum Extra

```
6
```

Answer

```
10 + 6 = 16
```

---

# ✅ Applications

- Productivity optimization
- Employee scheduling
- Network availability
- Service uptime
- Resource allocation

---

# ✅ Intuition

Instead of calculating all satisfied customers every time,

split the problem into two parts.

### Part 1

Customers already satisfied.

```
grumpy == 0
```

These customers are always happy.

---

### Part 2

Customers that can become satisfied.

Only customers where

```
grumpy == 1
```

can benefit from the technique.

Use a sliding window to find the interval giving the **maximum extra customers**.

Finally,

```
Answer

=

Already Satisfied

+

Maximum Extra
```

---

# ✅ Algorithm

1. Calculate already satisfied customers.
2. Build the first window of size `minutes`.
3. Count only customers where

```
grumpy == 1
```

4. Store the gain.
5. Slide the window.
6. Remove left contribution.
7. Add right contribution.
8. Update maximum gain.
9. Return

```
alreadySatisfied + maxExtra
```

---

# ✅ Complete Java Code

```java
class Solution {

    public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {

        int satisfied = 0;

        // Customers already satisfied
        for (int i = 0; i < customers.length; i++) {
            if (grumpy[i] == 0) {
                satisfied += customers[i];
            }
        }

        // First window
        int extra = 0;

        for (int i = 0; i < minutes; i++) {
            if (grumpy[i] == 1) {
                extra += customers[i];
            }
        }

        int maxExtra = extra;

        int left = 0;

        // Sliding Window
        for (int right = minutes; right < customers.length; right++) {

            if (grumpy[left] == 1) {
                extra -= customers[left];
            }

            left++;

            if (grumpy[right] == 1) {
                extra += customers[right];
            }

            maxExtra = Math.max(maxExtra, extra);
        }

        return satisfied + maxExtra;
    }
}
```

---

# ✅ Dry Run

```
customers = [1,0,1,2,1,1,7,5]

grumpy    = [0,1,0,1,0,1,0,1]

minutes = 3
```

Already satisfied

```
1 + 1 + 1 + 7 = 10
```

---

First Window

```
[1,0,1]

Extra = 0

maxExtra = 0
```

---

Slide

```
[0,1,2]

Extra = 2

maxExtra = 2
```

---

Slide

```
[1,2,1]

Extra = 2

maxExtra = 2
```

---

Slide

```
[2,1,1]

Extra = 3

maxExtra = 3
```

---

Slide

```
[1,1,7]

Extra = 1

maxExtra = 3
```

---

Slide

```
[1,7,5]

Extra = 6

maxExtra = 6
```

---

Answer

```
Already Satisfied

10

+

Maximum Extra

6

=

16
```

---

# ✅ Edge Cases

### Entire Owner Calm

```
grumpy = [0,0,0]

Answer = Sum of all customers
```

---

### Owner Always Grumpy

```
grumpy = [1,1,1]

Answer = Maximum Window Sum
```

---

### minutes = 1

Find the single grumpy minute with the most customers.

---

### minutes = n

Every customer becomes satisfied.

Answer = Total Sum

---

# ✅ Time & Space Complexity

| Complexity | Value |
|------------|--------|
| Time | **O(n)** |
| Space | **O(1)** |

---

# ✅ Pattern Learned

This problem introduces a new Fixed Size Sliding Window pattern:

```
Already Satisfied Customers
            +
Maximum Gain Window
            =
Final Answer
```

Unlike previous problems that directly compute a window sum, here we first calculate a **base value** (already satisfied customers) and then use a sliding window to find the **maximum additional gain**.

---

# ⭐ Pattern Recognition Tip

Whenever a problem says:

- A value is **already counted**.
- You can improve the result for **exactly `k` consecutive elements**.
- You need the **maximum improvement**.

Think:

> **Base Value + Fixed Size Sliding Window (Maximum Gain Window)**

This pattern appears in scheduling, resource optimization, and several interview problems.