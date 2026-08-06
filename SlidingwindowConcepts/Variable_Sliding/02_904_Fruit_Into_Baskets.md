# 📘 904. Fruit Into Baskets

---

# ✅ Introduction

You are walking through a row of fruit trees.

Each tree produces one type of fruit.

You have only **two baskets**, and each basket can store **only one type of fruit**.

Starting from any tree, move only to the right and collect exactly one fruit from each tree.

Stop when you encounter a third fruit type.

Return the **maximum number of fruits** you can collect.

---

# ✅ Mind Map (ASCII)

```text
FRUIT INTO BASKETS
│
├── Input
│      └── fruits[]
│
├── Goal
│      └── Longest subarray with
│          At Most 2 Distinct Fruits
│
├── Technique
│      ├── Variable Sliding Window
│      └── HashMap
│
└── Complexity
       └── O(n)
```

---

# ✅ Definition

Find the **longest contiguous subarray** containing **at most two distinct fruit types**.

The basket story is simply another way of saying

```
At Most 2 Distinct Elements
```

---

# ✅ Real-life Analogy

You have two shopping bags.

Each bag can carry only one fruit type.

As you walk through the farm,

you keep collecting fruits.

The moment you see a third fruit type,

one of your bags becomes useless,

so you must throw away fruits from the beginning until only two fruit types remain.

---

# ✅ Why Variable Sliding Window?

The answer length is **not fixed**.

Sometimes you collect

```
3 fruits
```

Sometimes

```
10 fruits
```

The window changes dynamically.

Therefore,

Variable Sliding Window.

---

# ✅ Characteristics

- Window size changes
- At Most 2 Distinct Elements
- Uses HashMap
- Expand → Shrink → Expand
- Longest Valid Window

---

# ✅ Operations

1. Expand the window.
2. Store fruit frequency in HashMap.
3. If distinct fruits become more than 2,
   shrink the window.
4. Remove fruit types whose count becomes zero.
5. Update maximum window length.

---

# ✅ Visual Diagram

Example

```
fruits = [1,2,3,2,2]
```

```
Window

[1 2]

Distinct = 2

Valid
```

↓

```
[1 2 3]

Distinct = 3

Invalid
```

↓

Shrink

```
[2 3]

Distinct = 2

Valid
```

↓

Expand

```
[2 3 2]

Valid
```

↓

Expand

```
[2 3 2 2]

Valid
```

Maximum Length

```
4
```

---

# ✅ Applications

- Longest Substring with At Most K Distinct Characters
- Cache Management
- Inventory Tracking
- Frequency Counting Problems

---

# ✅ Intuition

Ignore the basket story.

Think of the problem as

```
Find the longest subarray

containing at most

2 distinct numbers.
```

The HashMap stores

```
Fruit Type → Frequency
```

As long as

```
map.size() <= 2
```

keep expanding.

If

```
map.size() > 2
```

shrink from the left until only two fruit types remain.

---

# ✅ Algorithm

1. Create a HashMap.
2. Expand the window.
3. Add the current fruit.
4. If more than 2 fruit types exist,
   shrink the window.
5. Remove fruits whose frequency becomes zero.
6. Update maximum window length.
7. Return the maximum.

---

# ✅ Complete Java Code

```java
class Solution {

    public int totalFruit(int[] fruits) {

        HashMap<Integer, Integer> map = new HashMap<>();

        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < fruits.length; right++) {

            map.put(fruits[right],
                    map.getOrDefault(fruits[right], 0) + 1);

            while (map.size() > 2) {

                map.put(fruits[left],
                        map.get(fruits[left]) - 1);

                if (map.get(fruits[left]) == 0) {
                    map.remove(fruits[left]);
                }

                left++;
            }

            maxLength = Math.max(maxLength,
                                 right - left + 1);
        }

        return maxLength;
    }
}
```

---

# ✅ Dry Run

Input

```
fruits = [1,2,3,2,2]
```

Initial

```
left = 0

map = {}

maxLength = 0
```

---

Add 1

```
map = {1=1}

Length = 1

max = 1
```

---

Add 2

```
map = {1=1,2=1}

Length = 2

max = 2
```

---

Add 3

```
map = {1=1,2=1,3=1}

Distinct = 3

Invalid
```

Shrink

Remove 1

```
map = {2=1,3=1}

left = 1
```

Valid again

Length = 2

---

Add 2

```
map = {2=2,3=1}

Length = 3

max = 3
```

---

Add 2

```
map = {2=3,3=1}

Length = 4

max = 4
```

Answer

```
4
```

---

# ✅ Edge Cases

### Only One Fruit Type

```
[2,2,2]

Answer = 3
```

---

### Exactly Two Fruit Types

```
[1,2,2,1]

Answer = 4
```

---

### Every Fruit Different

```
[1,2,3,4]

Answer = 2
```

---

# ✅ Time & Space Complexity

| Complexity | Value |
|------------|--------|
| Time | **O(n)** |
| Space | **O(2)** ≈ **O(1)** (at most 3 keys temporarily while shrinking) |

---

# ⭐ Pattern Learned

```
Variable Sliding Window
            +
HashMap
            +
At Most K Distinct Elements
            =
Longest Valid Window
```

---

# ⭐ Pattern Recognition Tip

Whenever a problem says

- At Most K Distinct
- At Most K Types
- At Most K Categories

Think immediately

```
Variable Sliding Window

+

HashMap (Frequency Count)
```

This is one of the most important sliding window patterns and is the foundation for solving problems like

- 159. Longest Substring with At Most Two Distinct Characters
- 340. Longest Substring with At Most K Distinct Characters
- 992. Subarrays with K Different Integers
```