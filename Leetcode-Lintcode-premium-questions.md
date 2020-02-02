## Two Pointer

### Longest Substring with Same Letters after Replacement

The longest substring will always contain the most frequent character, in that way, we do not need to change the maxCount(largest count of a single, unique character in the current window).

### Find All Anagrams in a String (Sliding window anagram matching)
Refer the template in leetcode submitted solution for these kind of questions.

### Permutations-II (With duplicates)
Solution : https://leetcode.com/problems/permutations/discuss/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning)
Similar: Subsets, subsets-ii, combination-sum etc (https://leetcode.com/problems/permutations/discuss/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning))

### Decode ways
Good dp problem

### Minimum Window Substring
Sliding window problem : https://leetcode.com/problems/minimum-window-substring/

### Lowest Common Ancestor of a Binary Tree

### Insert Interval
sort by start time (Similar: merge intervals)

### Non-overlapping Interval
sort by end time

### Time Interval
http://buttercola.blogspot.com/2019/04/lintcode-821-time-intersection.html

### Serialize and De-Serialize binary tree
Use pre-order, delimiter(",") and marker(#) for null

### Task Scheduler
Good question -> get most frequently occurring job j -> t, create t-1 chunks sized n+1, add count of all the jobs with frequency same as j. So ans -> (t-1)*(n+1)+maxCount  

### Sort Colors


### Graph valid tree
Undirected, valid -> all should be connected, no cycle, DFS approach with visited array (marking the visit permanently not unmarking like recursionStack array) and check parent, BFS approach with visited array and check parent.

### Number of Longest Increasing Subsequence
DP approach : Two arrays 1. LIS array 2. Count of LIC array till. As you update LIS array on finding bigger length then update count array as well and in the last sum up all count[i] for all i with max value.


### Set Union (Union find)
Problem : https://www.lintcode.com/problem/set-union/description
Solution : https://www.jiuzhang.com/solution/set-union/#tag-other

### Decode String (V.Good question on string parsing)
In these type of question first figure out all type of chars that may appear then proceed.

### Sqrt(X) 
Binary search or babylonian method (will work for double values as well)

### LCA of Deepest leaves
1. Keeping depth variable in node : Post order, on every node check the depth of child nodes if equal then root is LCA else go to bigger depth child node.
2. Keep global deepest variable and if left depth and right depth both equals deepest then return that.

### Increasing Triplet Subsequence

### Maximum swap
Good question to get hands-on on questions where order and value both are important.

### No. of corner rectangles
O(n^2 * m)

### Maximum Subarray IV (Largest sum subarray with at-least k numbers)
https://aaronice.gitbooks.io/lintcode/array/maximum-subarray-iv.html

### Subarray Sum Equals K
https://aaronice.gitbooks.io/lintcode/array/subarray-sum-equals-k.html

### Minimum Swaps To Make Sequences Increasing (Didn't understand)

### Digital coverage Lintcode
https://code.dennyzhang.com/digital-coverage
https://zhuanlan.zhihu.com/p/37136868

### Course Schedule I & Course Schedule II
Topological sort logic

### Largest Plus Sign
Didn't understand quite well

### Partition to K Equal Sum Subsets
Good question on dp (0/1 knapsack)

### BST successor

 public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
 if (root == null || p == null) {
     return null;
 }

 if (p.right != null) {
     return findMin(p.right);
 }

 // Case 2: p.right == null
 TreeNode succ = null;
 TreeNode q = root;

 while (q != null) {
     if (q.val > p.val) {
         succ = q;
         q = q.left;
     } else if (q.val < p.val) {
         q = q.right;
     } else {
         break;
     }
 }

 return succ;
}

private TreeNode findMin(TreeNode root) {
 TreeNode p = root;

 while (p.left != null) {
     p = p.left;
 }

 return p;
} }
