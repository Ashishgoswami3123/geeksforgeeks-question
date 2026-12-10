## 01. Max and Min in Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-and-min-element-in-binary-tree/1)

### Problem Description

**Task:** Given the root of a Binary Tree, find the maximum and minimum element present in the tree.

#### Examples

##### Example 1

- **Input:**
```text
root[] = [2, 7, 5, N, 6, N, 9, 1, 11, 4]
```
- **Output:**
```text
11 1
```
- **Explanation:** The maximum and minimum element in this binary tree is 11 and 1 respectively.

##### Example 2

- **Input:**
```text
root[] = [6, 5, 8, 2]
```
- **Output:**
```text
8 2Explanation: The maximum and minimum element in this binary tree is 8 and 2 respectively.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-10 23:26:35
- **Status:** Correct
- **Marks:** 2

```java
/* Structure of Binary Tree Node
class Node {
    int data;
    Node left, right;

    Node(int data) {
        this.data = data;
        this.left = this.right = null;
    }
}*/

class Solution {
    public static int findMax(Node root) {
        // code here
        if(root==null) return Integer.MIN_VALUE;
        return Math.max(root.data,Math.max(findMax(root.left),findMax(root.right)));
    }

    public static int findMin(Node root) {
        // code here
        if(root==null) return Integer.MAX_VALUE;
        return Math.min(root.data,Math.min(findMin(root.left),findMin(root.right)));
        
    }
}
```

*Generated on: 12/10/2026, 11:27:04 PM*