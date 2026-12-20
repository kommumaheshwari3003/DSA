# 1456. Maximum Number of Vowels in a Substring of Given Length

## ✅ Pattern
Fixed Size Sliding Window

## ✅ Difficulty
Medium

---

## ✅ Introduction

Given a string `s` and integer `k`, find the maximum number of vowels present in any substring of length `k`.

---

## ✅ Pattern Recognition

Keywords

- Substring
- Length = k
- Maximum

👉 Fixed Size Sliding Window

---

## ✅ Mind Map (ASCII)

```text
MAXIMUM VOWELS

        |
        |
 Fixed Window
        |
 Count Vowels
        |
---------------
|             |
Leaving      Entering
Character    Character
        |
 Update Maximum
```

---

## ✅ Definition

Maintain only

- Window boundaries
- Vowel Count

No substring creation.

---

## ✅ Real-Life Analogy

Imagine a moving camera showing exactly **k letters**.

When it moves,

- one letter leaves
- one enters

Only update the vowel count.

---

## ✅ Why Sliding Window?

Instead of checking every substring again,

reuse previous vowel count.

---

## ✅ Characteristics

- Contiguous
- Fixed Window
- Count instead of Sum

---

## ✅ Brute Force

Generate every substring of size k.

Count vowels.

Time

```
O(n*k)
```

---

## ✅ Intuition

Keep

```
vowelCount
```

When moving

If leaving character is vowel

```
count--
```

If entering character is vowel

```
count++
```

---

## ✅ Algorithm

1. Count vowels in first window.
2. Store answer.
3. Move window.
4. Remove left vowel.
5. Add right vowel.
6. Update maximum.

---

## ✅ ASCII Visualization

```
abc iiidef

Window

[a b c]

↓

[b c i]

↓

[c i i]

↓

[i i i]
```

---

## ✅ Complete Java Code

```java
class Solution {

    public int maxVowels(String s, int k) {

        int count = 0;

        for(int i=0;i<k;i++){

            char ch = s.charAt(i);

            if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u')
                count++;
        }

        int max = count;

        for(int right=k;right<s.length();right++){

            char leftChar = s.charAt(right-k);

            if(leftChar=='a'||leftChar=='e'||leftChar=='i'||leftChar=='o'||leftChar=='u')
                count--;

            char rightChar = s.charAt(right);

            if(rightChar=='a'||rightChar=='e'||rightChar=='i'||rightChar=='o'||rightChar=='u')
                count++;

            max=Math.max(max,count);
        }

        return max;
    }
}
```

---

## ✅ Dry Run

```
s="abciiidef"

k=3
```

| Window | Remove | Add | Count | Max |
|---------|---------|------|-------|------|
| abc | - | - | 1 | 1 |
| bci | a | i | 1 | 1 |
| cii | b | i | 2 | 2 |
| iii | c | i | 3 | 3 |
| iid | i | d | 2 | 3 |
| ide | i | e | 2 | 3 |
| def | i | f | 1 | 3 |

---

## ✅ Common Mistakes

❌ Creating substrings.

❌ Recounting vowels.

❌ Forgetting first window.

---

## ✅ Edge Cases

- k = 1

- All vowels

- No vowels

- Entire string

---

## ✅ Time Complexity

```
O(n)
```

---

## ✅ Space Complexity

```
O(1)
```

---

## ✅ Similar Problems

- 643. Maximum Average Subarray
- 1343. Number of Subarrays of Size K
- First Negative Integer in Every Window

---

## ✅ Key Takeaways

✔ Fixed Window

✔ Maintain Count

✔ Don't Create Substrings

✔ Remove Left

✔ Add Right

✔ Update Maximum