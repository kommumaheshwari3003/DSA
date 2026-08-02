Sliding Window - Complete Guide

What is Sliding Window?

Sliding Window is an optimization technique for contiguousarrays/strings. Instead of recalculating every subarray from scratch, wereuse information from the previous window.

When to Use

Contiguous subarray or substring

Fixed size k

Longest/Shortest window

At Most K / Exactly K (advanced)

Fixed Size

Window size never changes.

[1 2 3] 4 5
  ↓
1 [2 3 4] 5
  ↓
1 2 [3 4 5]

Template:

// Build first window
// Save answer
for(int i=k;i<n;i++){
    // add nums[i]
    // remove nums[i-k]
    // update answer
}

Variable Size

Window expands and shrinks.

L R
a b c d

Expand →

L     R
a b c d

Condition breaks

  L   R
a b c d

Recognition Tricks

Contiguous?

Window size = k? → Fixed.

Longest/Shortest/At Most? → Variable.

Exactly K? → Often AtMost(K)-AtMost(K-1).

Common Mistakes

Creating new subarrays/substrings.

Recomputing every window.

Forgetting to process the first window.

Complexity

Usually O(n), because every element enters/leaves the window at mostonce.