# 1004. Max Consecutive Ones III

- **Difficulty:** Medium
- **Pattern:** Sliding Window
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

---

# Problem Statement

Given a binary array `nums` and an integer `k`, return the maximum number of consecutive `1`s if you can flip **at most `k` zeros**.

Example

```text
nums = [1,1,1,0,0,0,1,1,1,1,0]
k = 2

Answer = 6
```

---

# First Thought (Greedy)

Most beginners think like this:

```java
If number is 1
    Count it

If number is 0 and k > 0
    Flip it
    Count it
```

Sounds correct.

But let's test it.

---

## Example

```text
1 1 1 0 0 0 1 1 1 1 0
k = 2
```

Your algorithm flips the **first two zeros**.

```text
1 1 1 1 1 0 1 1 1 1 0
```

Longest consecutive ones

```text
11111

Length = 5
```

But the correct answer is

```text
6
```

So why?

Because the first zeros are **not always the best zeros to flip.**

---

# The Main Observation

Instead of asking

> Which zeros should I flip?

Ask

> What is the longest window containing at most **k zeros**?

These two questions are different.

---

## Think Like This

Suppose

```text
nums

1 1 1 0 0 0 1 1 1 1 0
```

Imagine drawing a window.

Initially

```text
L
R

1
```

Window contains

```text
1
```

Valid.

Move right.

```text
1 1
```

Still valid.

Move right.

```text
1 1 1
```

Still valid.

Move right.

```text
1 1 1 0
```

Zero count = 1

Still valid.

Move again.

```text
1 1 1 0 0
```

Zero count = 2

Still valid.

Move again.

```text
1 1 1 0 0 0
```

Zero count = 3

Not valid anymore.

Now what?

Should we restart?

No.

Just move the left pointer.

---

# Sliding Window Idea

Whenever

```text
Zero Count <= k
```

Window is valid.

Expand the window.

Whenever

```text
Zero Count > k
```

Window becomes invalid.

Shrink it from the left until it becomes valid again.

That's all.

---

# Why This Works

Suppose

```text
1 1 1 0 0 0 1 1
```

Window becomes invalid because

```text
Zeros = 3
```

Instead of throwing away everything,

remove elements from the left.

Eventually one zero leaves.

Now

```text
Zeros = 2
```

Window is valid again.

Continue expanding.

In this way, every possible valid window is checked automatically.

---

# Algorithm

Maintain

- Left Pointer
- Right Pointer
- Zero Count
- Maximum Length

For every element

### If it is 0

Increase zero count.

---

### If zero count becomes greater than k

Move left until

```text
Zero Count <= k
```

While moving left,

if the removed element is zero,

decrease zero count.

---

### Update Answer

Current window length

```text
right - left + 1
```

Store the maximum.

---

# Dry Run

## Input

```text
nums =

1 1 1 0 0 0 1 1 1 1 0

k = 2
```

Initially

```text
left = 0
zeros = 0
max = 0
```

---

## right = 0

```text
Window

1

Zeros = 0

Length = 1

Max = 1
```

---

## right = 1

```text
Window

11

Zeros = 0

Length = 2

Max = 2
```

---

## right = 2

```text
Window

111

Zeros = 0

Length = 3

Max = 3
```

---

## right = 3

Current value = 0

```text
Zeros = 1

Window

1110

Length = 4

Max = 4
```

---

## right = 4

Current value = 0

```text
Zeros = 2

Window

11100

Length = 5

Max = 5
```

---

## right = 5

Current value = 0

```text
Zeros = 3
```

Invalid.

Move left.

Remove

```text
1
```

Still

```text
Zeros = 3
```

Move left.

Remove

```text
1
```

Still

```text
Zeros = 3
```

Move left.

Remove

```text
1
```

Still

```text
Zeros = 3
```

Move left.

Remove

```text
0
```

Now

```text
Zeros = 2
```

Window becomes

```text
0 0

Length = 2

Max = 5
```

Continue.

---

## right = 6

Current value = 1

Window

```text
0 0 1
```

Length

```text
3
```

---

## right = 7

Window

```text
0 0 1 1
```

Length

```text
4
```

---

## right = 8

Window

```text
0 0 1 1 1
```

Length

```text
5
```

---

## right = 9

Window

```text
0 0 1 1 1 1
```

Length

```text
6

Max = 6
```

---

## right = 10

Current value = 0

```text
Zeros = 3
```

Invalid.

Move left.

Remove first zero.

```text
Zeros = 2
```

Window valid again.

Length

```text
6

Max = 6
```

Finished.

Answer

```text
6
```

---

# Visualization

```
Initially

L
R
1 1 1 0 0 0 1 1 1 1 0

-------------------------

Expand

L
      R
1 1 1 0 0

Zeros = 2 ✔

-------------------------

Expand

L
        R
1 1 1 0 0 0

Zeros = 3 ❌

Shrink

      L
        R
0 0 0

Zeros = 2 ✔

Continue Expanding

-------------------------

      L
            R
0 0 1 1 1 1

Length = 6
```

---

# Java Code

```java
class Solution {

    public int longestOnes(int[] nums, int k) {

        int left = 0;
        int zeroCount = 0;
        int maxLength = 0;

        for (int right = 0; right < nums.length; right++) {

            // Include current element
            if (nums[right] == 0) {
                zeroCount++;
            }

            // Shrink window if invalid
            while (zeroCount > k) {

                if (nums[left] == 0) {
                    zeroCount--;
                }

                left++;
            }

            // Update answer
            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

---

# Complexity Analysis

### Time Complexity

```text
O(n)
```

Each element enters the window once and leaves the window at most once.

Therefore both pointers move only forward.

---

### Space Complexity

```text
O(1)
```

Only a few variables are used.

---

# Sliding Window Pattern Used

```java
left = 0;

for (right = 0; right < n; right++) {

    // Expand window

    if (current element affects condition)
        update state;

    while (window becomes invalid) {

        remove left element;

        left++;
    }

    answer = max(answer, window length);
}
```

---

# Key Intuition to Remember

Whenever you see questions like

- Longest subarray with at most **k** zeros
- Longest substring with at most **k** distinct characters
- Longest window satisfying some condition

Don't think

> **Which elements should I choose?**

Instead think

> **Can I maintain a window that always satisfies the condition?**

For this problem, the condition is simply

```text
Zero Count <= k
```

As long as this condition is true,

- Expand the window.
- If it becomes false, shrink the window.
- Keep updating the maximum window size.

This is the core Sliding Window pattern used in many LeetCode problems.