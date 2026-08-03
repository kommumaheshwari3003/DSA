# Valid Parentheses

## 🧠 Mind Map
```text
Problem
  │
Read each character
  │
Opening bracket?
 ├─ Yes → Push to Stack
 └─ No
      │
 Stack Empty?
 ├─ Yes → Invalid
 └─ No
      │
Top matches?
 ├─ Yes → Pop
 └─ No → Invalid

End of string
 │
Stack Empty?
 ├─ Yes → Valid
 └─ No → Invalid
```

# 1. Problem Statement
Given a string containing only `()[]{}`, determine whether it is valid.

A string is valid if:
- Every opening bracket has a corresponding closing bracket.
- Brackets close in the correct order.
- Every closing bracket matches the most recent unmatched opening bracket.

# 2. Examples

| Input | Output |
|---|---|
| () | true |
| ()[]{} | true |
| (] | false |
| ([)] | false |
| {[]} | true |

# 3. Why Stack?
The last opening bracket must be closed first.
This is exactly **LIFO**, making Stack the perfect data structure.

# 4. Brute Force
Repeatedly remove `()`, `{}`, `[]` until no change occurs.

Drawbacks:
- Multiple scans
- Inefficient

Time: O(n²)

# 5. Optimal Intuition
- Push opening brackets.
- When a closing bracket appears:
  - If stack empty → invalid.
  - Pop top and compare.
- At end, stack must be empty.

# 6. Algorithm
1. Create empty stack.
2. Traverse string.
3. Push opening brackets.
4. For closing:
   - if empty return false
   - pop and compare
5. Return stack.isEmpty().

# 7. Dry Run

Input: "([{}])"

```text
( -> push   (
[ -> push   ([
{ -> push   ([{
} -> pop    ([
] -> pop    (
) -> pop    empty

Answer = true
```

Input: "([)]"

```text
( -> push
[ -> push
) -> top=[ mismatch
false
```

# 8. Complete Java Code

```java
import java.util.Stack;

public class ValidParentheses {

    public static boolean isValid(String s) {

        Stack<Character> stack = new Stack<>();

        for(char ch : s.toCharArray()){

            if(ch=='(' || ch=='{' || ch=='['){
                stack.push(ch);
            }
            else{

                if(stack.isEmpty())
                    return false;

                char top = stack.pop();

                if(ch==')' && top!='(')
                    return false;

                if(ch=='}' && top!='{')
                    return false;

                if(ch==']' && top!='[')
                    return false;
            }
        }

        return stack.isEmpty();
    }

    public static void main(String[] args){

        System.out.println(isValid("()"));
        System.out.println(isValid("([{}])"));
        System.out.println(isValid("([)]"));
        System.out.println(isValid("((("));
    }
}
```

# 9. Edge Cases

- Empty string -> true
- Single opening bracket -> false
- Single closing bracket -> false
- Extra opening brackets -> false
- Extra closing brackets -> false
- Wrong order -> false

# 10. Complexity

| Approach | Time | Space |
|---|---:|---:|
| Brute Force | O(n²) | O(1) |
| Stack | O(n) | O(n) |

# 11. Common Mistakes
- Forgetting stack.isEmpty() before pop()
- Comparing with peek() without removing
- Forgetting final stack.isEmpty()
- Mixing bracket types

# 12. Interview Follow-ups
- Longest Valid Parentheses
- Remove Outermost Parentheses
- Min Remove to Make Valid Parentheses
- Generate Parentheses

# 13. Revision Cheat Sheet

```text
Need recent unmatched opening?
↓

Use Stack

Opening -> Push
Closing -> Pop & Compare

End:
Stack Empty => Valid
Else Invalid

Time O(n)
Space O(n)
```

# 14. Summary
- Stack is the ideal DS because of LIFO.
- Push opening brackets.
- Closing brackets must match stack top.
- Always check empty before pop.
- Final stack must be empty.
