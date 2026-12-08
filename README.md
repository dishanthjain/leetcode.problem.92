# leetcode.problem.92

We use an iterative approach to reverse the nodes between positions left and right in one pass. By repeatedly moving the next node to the beginning of the sublist, we reverse the required section without changing node values. The dummy node handles reversal starting from the head.

Complexity Analysisz:

- Time Complexity: O(n) — We traverse the list once.
- Space Complexity: O(1) — We use only a few pointers.
