# Stack (LIFO)

## 🧠 Mind Map
```text
                 STACK
                    │
      ┌─────────────┼──────────────┐
      │             │              │
 Definition    Operations    Implementations
      │        push pop      Array Queue
      │        peek size     (using queues)
      │
 Applications
```

# 1. Introduction
A **Stack** is a linear data structure that follows **LIFO (Last In First Out)**.
The last element inserted is the first one removed.

## Real Life Analogy
- Stack of plates
- Browser Back button
- Undo in VS Code

## Definition
> A Stack is a linear data structure in which insertion and deletion occur only at one end called **Top**, following the **LIFO** principle.

## Why Stack?
- Undo operations
- Function call stack
- Parentheses matching
- DFS
- Expression evaluation

## Characteristics
- Linear DS
- LIFO
- One end (Top)
- Push/Pop O(1)

## Operations

### push(x)
Adds element to top.

### pop()
Removes top element.

### peek()
Returns top element.

### isEmpty()
Checks empty.

### size()
Returns number of elements.

## Visual
```text
push(10)

10

push(20)

20
10

push(30)

30
20
10

pop()

20
10
```

# Java Inbuilt Stack

```java
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<Integer> st = new Stack<>();

        st.push(10);
        st.push(20);
        st.push(30);

        System.out.println(st);
        System.out.println("Top = " + st.peek());
        System.out.println("Pop = " + st.pop());
        System.out.println(st);
        System.out.println("Empty? " + st.isEmpty());
        System.out.println("Size = " + st.size());
        System.out.println("Contains 10? " + st.contains(10));
        System.out.println("Position of 10 = " + st.search(10));
        st.clear();
        System.out.println(st);
    }
}
```

## Common Methods

| Method | Purpose | TC |
|---|---|---|
| push() | Insert | O(1) |
| pop() | Remove top | O(1) |
| peek() | View top | O(1) |
| isEmpty() | Empty? | O(1) |
| size() | Count | O(1) |
| search(x) | 1-based position from top | O(n) |
| contains(x) | Exists? | O(n) |
| clear() | Remove all | O(n) |

# Stack using Array

## Intuition
Maintain an integer `top`. Initially `-1`.
Push increments top then stores value.
Pop returns current top then decrements.

## Algorithm
Push:
1. If full -> Overflow.
2. top++
3. arr[top]=x

Pop:
1. If empty -> Underflow.
2. ans=arr[top]
3. top--
4. return ans

## Complete Code

```java
public class ArrayStack {
    private int[] arr;
    private int top;

    public ArrayStack(int capacity){
        arr=new int[capacity];
        top=-1;
    }

    public void push(int x){
        if(top==arr.length-1)
            throw new RuntimeException("Stack Overflow");
        arr[++top]=x;
    }

    public int pop(){
        if(isEmpty())
            throw new RuntimeException("Stack Underflow");
        return arr[top--];
    }

    public int peek(){
        if(isEmpty())
            throw new RuntimeException("Stack Empty");
        return arr[top];
    }

    public boolean isEmpty(){
        return top==-1;
    }

    public int size(){
        return top+1;
    }

    public static void main(String[] args){
        ArrayStack st=new ArrayStack(5);

        st.push(10);
        st.push(20);
        st.push(30);

        System.out.println(st.peek());
        System.out.println(st.pop());
        System.out.println(st.size());
    }
}
```

## Dry Run
```text
top=-1

push(10) top=0
[10]

push(20) top=1
[10,20]

peek ->20

pop ->20

top=0
```

## Edge Cases
- Push into full stack → Overflow
- Pop from empty stack → Underflow
- Peek on empty stack
- Capacity = 1

## Complexity

| Operation | Time |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| Space | O(n) |

# Stack using Two Queues

## Intuition
Queue is FIFO. Move elements between two queues so newest element always stays at front.

## Code

```java
import java.util.*;

class StackUsingTwoQueues{
    Queue<Integer> q1=new LinkedList<>();
    Queue<Integer> q2=new LinkedList<>();

    void push(int x){
        q2.add(x);
        while(!q1.isEmpty())
            q2.add(q1.remove());
        Queue<Integer> t=q1;
        q1=q2;
        q2=t;
    }

    int pop(){ return q1.remove(); }

    int top(){ return q1.peek(); }

    boolean empty(){ return q1.isEmpty(); }
}
```

Complexity:
- Push O(n)
- Pop O(1)
- Peek O(1)

# Stack using One Queue

## Intuition
Insert then rotate queue.

## Code

```java
import java.util.*;

class StackUsingOneQueue{
    Queue<Integer> q=new LinkedList<>();

    void push(int x){
        q.add(x);
        for(int i=0;i<q.size()-1;i++)
            q.add(q.remove());
    }

    int pop(){ return q.remove(); }

    int top(){ return q.peek(); }

    boolean empty(){ return q.isEmpty(); }
}
```

Complexity:
- Push O(n)
- Pop O(1)
- Peek O(1)

# Common Mistakes
- Forget overflow/underflow.
- Calling peek() on empty stack.
- Incorrect top update.
- Returning wrong value after pop.

# Interview Questions
- Implement Stack using Array
- Implement Stack using Queue
- Valid Parentheses
- Min Stack
- Next Greater Element
- Largest Rectangle in Histogram

# Revision Cheat Sheet
```text
LIFO
Top pointer
push()
pop()
peek()
O(1) push
O(1) pop
Undo
Recursion
DFS
Parentheses
```

# Summary
- Stack follows LIFO.
- One insertion/deletion end.
- Top stores last element.
- Arrays provide O(1) operations.
- Queue can simulate Stack using rotation.
