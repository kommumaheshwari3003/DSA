# 📘 1423. Maximum Points You Can Obtain from Cards

---

# ✅ Introduction

You are given an array `cardPoints`, where each element represents the points on a card.

You can pick exactly **k cards**.

Each pick can only be made from:

- the **beginning** of the array, or
- the **end** of the array.

Return the **maximum score** possible.

This problem looks different from a normal Sliding Window problem, but the trick is to think in reverse.

---

# ✅ Mind Map (ASCII)

```text
MAXIMUM POINTS FROM CARDS
│
├── Input
│     ├── cardPoints[]
│     └── k cards to pick
│
├── Goal
│     ├── Pick exactly k cards
│     ├── Only from front/back
│     └── Maximum score
│
├── Trick
│     ├── Instead of choosing k cards
│     └── Remove n-k consecutive cards
│
├── Approach
│     └── Sliding Window
│
└── Complexity
      └── O(n)
```

---

# ✅ Definition

Choose exactly **k** cards from either end.

Return the maximum total points.

---

# ✅ Real-life Analogy

Imagine a row of chocolates.

You are allowed to take chocolates only from the **left end** or the **right end**.

Instead of thinking about which chocolates to take,

think about **which consecutive chocolates are left behind**.

---

# ✅ Why Sliding Window?

Suppose

```
n = 7
k = 3
```

You must take

```
3 cards
```

which means

```
7−3 = 4 cards
```

will remain.

The remaining cards must always be **one continuous block**.

So instead of maximizing picked cards,

we minimize the sum of the remaining window.

---

# ✅ Characteristics

- Fixed Size Sliding Window
- Window size = n-k
- Find minimum window sum
- Answer = Total Sum − Minimum Window Sum

---

# ✅ Operations

1. Compute total array sum.
2. Find minimum sum subarray of size `n-k`.
3. Return

```
Total Sum − Minimum Window Sum
```

---

# ✅ Visual Diagram

Example

```
cardPoints = [1,2,3,4,5,6,1]

k = 3
```

Total Sum

```
22
```

Window Size

```
n-k = 4
```

Possible remaining windows

```
[1 2 3 4] = 10

[2 3 4 5] = 14

[3 4 5 6] = 18

[4 5 6 1] = 16
```

Minimum Window

```
10
```

Answer

```
22−10 = 12
```

---

# ✅ Applications

- Budget optimization
- Resource allocation
- Choosing items from boundaries
- Game strategy
- Maximum score problems

---

# ✅ Intuition

Picking from both ends feels difficult.

Instead,

ask yourself

> Which cards are NOT picked?

Those cards must always form one continuous window.

Now the problem becomes

> Find the minimum sum window of size `n-k`.

---

# ✅ Algorithm

1. Compute total sum.
2. If

```
k == n
```

return total sum.

3. Compute first window of size

```
n-k
```

4. Store minimum window sum.
5. Slide the window.
6. Update minimum sum.
7. Return

```
totalSum − minimumWindowSum
```

---

# ✅ Complete Java Code

```java
class Solution {

    public int maxScore(int[] cardPoints, int k) {

        int n = cardPoints.length;

        int totalSum = 0;

        for (int num : cardPoints) {
            totalSum += num;
        }

        if (k == n) {
            return totalSum;
        }

        int windowSize = n - k;

        int windowSum = 0;

        for (int i = 0; i < windowSize; i++) {
            windowSum += cardPoints[i];
        }

        int minSum = windowSum;

        int left = 0;

        for (int right = windowSize; right < n; right++) {

            windowSum -= cardPoints[left];
            left++;

            windowSum += cardPoints[right];

            minSum = Math.min(minSum, windowSum);
        }

        return totalSum - minSum;
    }
}
```

---

# ✅ Dry Run

Input

```
cardPoints = [1,2,3,4,5,6,1]

k = 3
```

Total Sum

```
22
```

Window Size

```
4
```

---

First Window

```
[1 2 3 4]

Sum = 10

min = 10
```

---

Slide

```
[2 3 4 5]

Sum = 14

min = 10
```

---

Slide

```
[3 4 5 6]

Sum = 18

min = 10
```

---

Slide

```
[4 5 6 1]

Sum = 16

min = 10
```

Answer

```
22−10 = 12
```

---

# ✅ Edge Cases

### Pick Every Card

```
k = n

Answer = Total Sum
```

---

### Pick One Card

```
Return maximum of

First Card

Last Card
```

---

### Minimum Window at End

Works correctly.

---

### Minimum Window at Beginning

Works correctly.

---

# ✅ Time & Space Complexity

| Complexity | Value |
|------------|--------|
| Time | **O(n)** |
| Space | **O(1)** |

---

# ✅ Pattern Learned

This is a **Fixed Size Sliding Window** problem with a **reverse thinking** trick.

Instead of finding the **maximum picked sum**, find the **minimum remaining sum**.

```
Total Sum
      ↓
Window Size = n-k
      ↓
Find Minimum Window Sum
      ↓
Answer = Total Sum − Minimum Window Sum
```

---

# ⭐ Pattern Recognition Tip

Whenever you see:

- Pick elements only from the **front and back**
- Pick **exactly k** elements
- Maximize or minimize the score

Think:

> **What remains after picking?**

If the remaining elements form a **continuous subarray**, convert the problem into a **Fixed Size Sliding Window** problem on the remaining window.