# 402. Remove K Digits

**Difficulty:** Medium  
**Topic:** Monotonic Stack, Greedy

---

# Problem Statement

Given a non-negative integer `num` represented as a string and an integer `k`, remove exactly `k` digits from the number so that the new number is the **smallest possible**.

Return the resulting number as a string.

> **Note:**
>
> - The output should not contain leading zeros.
> - If all digits are removed, return `"0"`.

---

## Example 1

```text
Input:
num = "1432219"
k = 3

Output:
"1219"
```

**Explanation**

Remove `4`, `3`, and `2`.

```text
1432219
 ↓ ↓  ↓
1219
```

---

## Example 2

```text
Input:
num = "10200"
k = 1

Output:
"200"
```

Explanation

```text
10200
↑

Remove 1

0200

Remove leading zeros

200
```

---

## Example 3

```text
Input:
num = "10"
k = 2

Output:
0
```

---

# Intuition

The most significant (leftmost) digits contribute the most to the value of a number.

Whenever a **larger digit appears before a smaller digit**, removing the larger digit makes the number smaller.

Example

```text
52
```

Remove one digit.

Option 1

```text
Remove 5

2
```

Option 2

```text
Remove 2

5
```

Obviously,

```text
2 < 5
```

So removing **5** gives the smallest number.

---

Another example

```text
763
```

When reading

```text
7 6
```

Since

```text
7 > 6
```

Removing `7` makes the number smaller.

The same idea applies throughout the entire string.

---

# Key Observation

Whenever

```text
Previous Digit > Current Digit
```

and we still have removals left (`k > 0`),

we should remove the previous digit.

This naturally leads to a **Monotonic Increasing Stack**.

---

# Why Monotonic Increasing Stack?

The stack always stores digits in increasing order.

Whenever the current digit is smaller than the top of the stack,

remove larger digits until

- stack becomes empty
- top becomes smaller
- or `k` becomes 0

---

Example

```text
1432219
```

Process step by step

```text
Read 1

Stack

1
```

Read 4

```text
1 4
```

Read 3

```text
4 > 3

Pop 4

Push 3

Stack

1 3
```

Read 2

```text
3 > 2

Pop 3

Push 2

Stack

1 2
```

This greedy removal always produces the smallest number.

---

# Algorithm

For every digit:

```text
While

Stack is not empty
AND
Top > Current Digit
AND
k > 0

↓

Pop
k--
```

Then

```text
Push Current Digit
```

After processing every digit

If `k > 0`

remove remaining digits from the end.

Finally,

remove leading zeros.

If nothing remains,

return `"0"`.

---

# Dry Run

Input

```text
num = "1432219"
k = 3
```

| Current Digit | Stack Before | Action | Stack After | k |
|---------------|-------------|--------|-------------|---|
| 1 | [] | Push | [1] | 3 |
| 4 | [1] | Push | [1,4] | 3 |
| 3 | [1,4] | Pop 4, Push 3 | [1,3] | 2 |
| 2 | [1,3] | Pop 3, Push 2 | [1,2] | 1 |
| 2 | [1,2] | Push | [1,2,2] | 1 |
| 1 | [1,2,2] | Pop 2, Push 1 | [1,2,1] | 0 |
| 9 | [1,2,1] | Push | [1,2,1,9] | 0 |

Final Answer

```text
1219
```

---

# Java Solution (Using Stack)

```java
import java.util.Stack;

class Solution {
    public String removeKdigits(String num, int k) {

        Stack<Character> stack = new Stack<>();

        for (char digit : num.toCharArray()) {

            while (!stack.isEmpty() &&
                   k > 0 &&
                   stack.peek() > digit) {

                stack.pop();
                k--;
            }

            stack.push(digit);
        }

        while (k > 0) {
            stack.pop();
            k--;
        }

        StringBuilder sb = new StringBuilder();

        for (char ch : stack) {
            sb.append(ch);
        }

        while (sb.length() > 0 && sb.charAt(0) == '0') {
            sb.deleteCharAt(0);
        }

        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```

---

# Can We Solve Without Stack?

Yes.

Instead of using a `Stack<Character>`, we can directly use a `StringBuilder`.

Why?

Because `StringBuilder` supports all operations required for a stack.

---

# Stack Operations vs StringBuilder Operations

| Stack | StringBuilder |
|--------|---------------|
| `push(ch)` | `append(ch)` |
| `pop()` | `deleteCharAt(sb.length()-1)` |
| `peek()` | `charAt(sb.length()-1)` |
| `isEmpty()` | `sb.length() == 0` |

Thus, a `StringBuilder` can act exactly like a stack.

---

# Java Solution (Using StringBuilder as Stack)

```java
class Solution {
    public String removeKdigits(String num, int k) {

        StringBuilder sb = new StringBuilder();

        for (char digit : num.toCharArray()) {

            while (sb.length() > 0 &&
                   k > 0 &&
                   sb.charAt(sb.length() - 1) > digit) {

                sb.deleteCharAt(sb.length() - 1);
                k--;
            }

            sb.append(digit);
        }

        while (k > 0 && sb.length() > 0) {
            sb.deleteCharAt(sb.length() - 1);
            k--;
        }

        while (sb.length() > 0 && sb.charAt(0) == '0') {
            sb.deleteCharAt(0);
        }

        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```

---

# Why Does StringBuilder Work?

Suppose

```text
Stack

1
4
3
```

Equivalent `StringBuilder`

```java
StringBuilder sb = new StringBuilder("143");
```

### Push

Stack

```java
stack.push('2');
```

StringBuilder

```java
sb.append('2');
```

Result

```text
1432
```

---

### Peek

Stack

```java
stack.peek();
```

StringBuilder

```java
sb.charAt(sb.length()-1);
```

Returns

```text
2
```

---

### Pop

Stack

```java
stack.pop();
```

StringBuilder

```java
sb.deleteCharAt(sb.length()-1);
```

Result

```text
143
```

Thus, `StringBuilder` behaves exactly like a stack for this problem.

---

# Time Complexity

Each digit is

- pushed once
- popped at most once

Therefore

```text
Time Complexity : O(n)
```

---

# Space Complexity

```text
O(n)
```

---

# Key Takeaways

- Think greedily: remove larger digits before smaller digits.
- Maintain a **monotonic increasing stack**.
- If `k` remains after traversal, remove digits from the end.
- Remove leading zeros before returning.
- If the result becomes empty, return `"0"`.
- `StringBuilder` can be used as a lightweight replacement for `Stack<Character>` because it supports equivalent push, pop, and peek operations.