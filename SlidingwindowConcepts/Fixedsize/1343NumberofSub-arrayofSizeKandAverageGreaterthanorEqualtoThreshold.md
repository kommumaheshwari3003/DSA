# 📘 1343. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold

---

# ✅ Introduction

Given an integer array `arr`, find the number of contiguous subarrays of **fixed size `k`** whose **average is greater than or equal to `threshold`**.

This is a classic **Fixed Size Sliding Window** problem.

---

# ✅ Mind Map (ASCII)

```text
NUMBER OF SUBARRAYS OF SIZE K
│
├── Input
│     ├── Integer array
│     ├── Window size = k
│     └── Threshold
│
├── Goal
│     └── Count windows whose average >= threshold
│
├── Approaches
│     ├── Brute Force
│     └── Sliding Window
│
└── Complexity
      ├── Brute Force → O(n × k)
      └── Sliding Window → O(n)
```

---

# ✅ Definition

Find every contiguous subarray of size `k`.

Calculate its average.

If

```
Average >= Threshold
```

increase the count.

Return the total count.

---

# ✅ Real-life Analogy

Suppose a teacher wants to check every **group of 5 students**.

If the **average marks** of the group are at least **70**, the group qualifies.

Instead of recalculating the total marks for every new group,
remove the student leaving the group and add the new student entering it.

Exactly how Sliding Window works.

---

# ✅ Why Sliding Window?

The window size is **fixed (k)**.

Each new window differs by only:

- One element leaving
- One element entering

So instead of recalculating everything, update the sum.

---

# ✅ Characteristics

- Contiguous subarray
- Fixed window size
- Count number of valid windows
- Sum can be updated efficiently

---

# ✅ Operations

1. Compute first window sum.
2. Check if average ≥ threshold.
3. Slide window.
4. Remove left element.
5. Add right element.
6. Repeat until end.

---

# ✅ Visual Diagram

Example

```
arr = [2,2,2,2,5,5,5,8]
k = 3
threshold = 4
```

Window 1

```
[2 2 2] 2 5 5 5 8
 Sum = 6
 Avg = 2
```

↓

Slide

```
2 [2 2 2] 5 5 5 8
 Sum = 6
 Avg = 2
```

↓

Slide

```
2 2 [2 2 5] 5 5 8
 Sum = 9
 Avg = 3
```

↓

Slide

```
2 2 2 [2 5 5] 5 8
 Sum = 12
 Avg = 4 ✅
```

↓

Slide

```
2 2 2 2 [5 5 5] 8
 Sum = 15
 Avg = 5 ✅
```

↓

Slide

```
2 2 2 2 5 [5 5 8]
 Sum = 18
 Avg = 6 ✅
```

Answer = **3**

---

# ✅ Applications

- Moving averages
- Sensor readings
- Temperature monitoring
- Financial analysis
- Network traffic analysis

---

# ✅ Intuition

A brute-force solution recalculates the sum for every window.

Instead,

- Build the first window.
- Keep its sum.
- Remove one element.
- Add one element.

Now the next window sum is ready in O(1).

---

# ✅ Important Observation

Average condition

```
sum / k >= threshold
```

Multiply both sides by `k`

```
sum >= threshold × k
```

Now we don't need division at all.

Only compare sums.

This makes the solution cleaner and slightly faster.

---

# ✅ Algorithm

1. Compute the first window sum.
2. Store

```
target = threshold × k
```

3. If

```
sum >= target
```

increase count.

4. Slide the window.

5. Remove left element.

6. Add right element.

7. Again compare

```
sum >= target
```

8. Continue until the end.

---

# ✅ Complete Java Code

```java
class Solution {

    public int numOfSubarrays(int[] arr, int k, int threshold) {

        int sum = 0;
        int count = 0;
        int target = threshold * k;

        // Build first window
        for (int i = 0; i < k; i++) {
            sum += arr[i];
        }

        if (sum >= target) {
            count++;
        }

        int left = 0;

        // Slide the window
        for (int right = k; right < arr.length; right++) {

            sum -= arr[left];
            left++;

            sum += arr[right];

            if (sum >= target) {
                count++;
            }
        }

        return count;
    }
}
```

---

# ✅ Dry Run

Input

```
arr = [2,2,2,2,5,5,5,8]
k = 3
threshold = 4
```

Target

```
4 × 3 = 12
```

### First Window

```
[2 2 2]

Sum = 6

6 >= 12 ❌

Count = 0
```

---

### Slide 1

Remove 2

Add 2

```
[2 2 2]

Sum = 6

6 >= 12 ❌
```

Count = 0

---

### Slide 2

Remove 2

Add 5

```
[2 2 5]

Sum = 9

9 >= 12 ❌
```

Count = 0

---

### Slide 3

Remove 2

Add 5

```
[2 5 5]

Sum = 12

12 >= 12 ✅
```

Count = 1

---

### Slide 4

Remove 2

Add 5

```
[5 5 5]

Sum = 15

15 >= 12 ✅
```

Count = 2

---

### Slide 5

Remove 5

Add 8

```
[5 5 8]

Sum = 18

18 >= 12 ✅
```

Count = 3

Final Answer

```
3
```

---

# ✅ Edge Cases

### Single Window

```
arr = [5]
k = 1
threshold = 5

Answer = 1
```

---

### No Valid Window

```
arr = [1,1,1,1]

Answer = 0
```

---

### Every Window Valid

```
arr = [10,10,10,10]

Answer = n-k+1
```

---

### Negative Numbers

Works correctly because we compare sums.

---

# ✅ Time & Space Complexity

| Complexity | Value |
|------------|--------|
| Time | **O(n)** |
| Space | **O(1)** |

---

# ✅ Sliding Window Pattern Learned

```
Build First Window
        ↓
Process First Window
        ↓
Slide Window
        ↓
Remove Left
        ↓
Add Right
        ↓
Update Answer
        ↓
Repeat
```

This is one of the most common **Fixed Size Sliding Window** templates used in interviews.