## 01. Minimum in BST

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-element-in-bst/1)

### Problem Description

**Task:** Given a Binary Search Tree, find the minimum in the given BST. ExamplesInput: root = [5, 4, 6, 3, N, N, 7, 1]

#### Examples

##### Example 1

- **Output:**
```text
-1Explanation: The root of the BST is NULL.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-24 22:36:08
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int minValue(Node root) {
       Node temp = root;
       while(temp.left!=null){
           temp = temp.left;
       }
        
        return temp.data;
        
    }
}
```

*Generated on: 12/24/2026, 10:37:01 PM*