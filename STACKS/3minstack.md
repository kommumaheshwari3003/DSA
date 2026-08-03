155. MinStack
✅ Introduction
Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

✅ Mind Map (ASCII)
Code
MIN STACK
 ├── Definition
 ├── Operations
 │    ├── push(x)
 │    ├── pop()
 │    ├── top()
 │    └── getMin()
 ├── Approaches
 │    ├── Two Stacks
 │    └── One Stack + min variable
 ├── Applications
 │    ├── Track min in O(1)
 │    └── Useful in range queries
 └── Complexity
      └── All operations O(1)
✅ Definition
A Min Stack is a stack that, in addition to normal stack operations, can return the minimum element in the stack in O(1) time.

✅ Real-life Analogies
Imagine a pile of exam papers where you always want to know the paper with the lowest score without scanning all papers.

Min Stack keeps track of the "lowest score so far" at each stage.

✅ Why Stack?
Stack naturally supports LIFO operations.

By pairing stack operations with min tracking, we can efficiently maintain the minimum.

✅ Characteristics
Supports normal stack operations.

Maintains minimum element at each stage.

Achieves O(1) for all operations.

✅ Operations
push(x) → insert element.

pop() → remove top element.

top() → return top element.

getMin() → return minimum element.

✅ Visual Diagrams
Two Stack Approach

Code
Main Stack: [ -2, 0, -3 ]
Min Stack : [ -2, -3 ]
Top of min stack always holds current minimum.

One Stack Approach

Code
Stack: [ -2, 0, -2, -3 ]
Min   : -3
Old minimums are stored before updating.

✅ Applications
Range minimum queries.

Dynamic tracking of smallest values.

Useful in algorithms requiring quick min lookups.



✅ Intuition
To get minimum in O(1), we must avoid scanning the stack.

Maintain a helper structure (extra stack or encoded values) to track minimums.

✅ Algorithm
Two Stack Approach
Push value to main stack.

If minStack empty or val <= minStack.peek(), push val to minStack.

On pop, if popped == minStack.peek(), pop minStack too.

getMin() → return minStack.peek().

One Stack Approach
Track current min in a variable.

On push, if val <= min, push old min first, then update min, then push val.

On pop, if popped == min, restore old min by popping again.

getMin() → return min variable.


✅ Complete Java Code
🔹 Two Stack Approach
java
class MinStack {
    private Stack<Integer> stack = new Stack<>();
    private Stack<Integer> minStack = new Stack<>();

    public void push(int val) {
        stack.push(val);
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val);
        }
    }

    public void pop() {
        int removed = stack.pop();
        if (removed == minStack.peek()) {
            minStack.pop();
        }
    }

    public int top() { return stack.peek(); }
    public int getMin() { return minStack.peek(); }
}


🔹 One Stack Approach
java
class MinStack {
    private Stack<Integer> stack = new Stack<>();
    private int min = Integer.MAX_VALUE;

    public void push(int val) {
        if (val <= min) {
            stack.push(min);   // save old min
            min = val;
        }
        stack.push(val);
    }

    public void pop() {
        int removed = stack.pop();
        if (removed == min) {
            min = stack.pop(); // restore old min
        }
    }

    public int top() { return stack.peek(); }
    public int getMin() { return min; }
}

✅ Dry Run
Input:

Code
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]
Steps (Two Stack):

push(-2) → stack=[-2], minStack=[-2]

push(0) → stack=[-2,0], minStack=[-2]

push(-3) → stack=[-2,0,-3], minStack=[-2,-3]

getMin() → -3

pop() → removes -3 → minStack=[-2]

top() → 0

getMin() → -2

✅ Edge Cases
Empty stack → handle gracefully.

Multiple same minimums → minStack tracks duplicates.

Large values → works fine.

✅ Time & Space Complexity
push → O(1)

pop → O(1)

top → O(1)

getMin → O(1)

Space → O(n) (extra stack or encoded values)

✅ Complexity Comparison
Two Stack → simple, intuitive, O(n) space.

One Stack → saves space, slightly trickier logic, still O(n) space but fewer pushes.

✅ Common Mistakes
Forgetting to pop from minStack when min is removed.

Not handling duplicates correctly.

Forgetting to restore old min in one-stack approach.

✅ Interview Questions
Can you implement MinStack without extra space?

How would you extend this to get max in O(1)?

Can you support both min and max simultaneously?

✅ Revision Cheat Sheet
Two Stack → main + minStack.

One Stack → store old min before updating.

All ops O(1).

Edge cases: duplicates, empty stack.

✅ Summary
MinStack is a special stack that supports retrieving the minimum in O(1).

Two Stack Approach: straightforward, uses helper stack.

One Stack Approach: clever, stores old min values.
Both are optimal with O(1) operations.