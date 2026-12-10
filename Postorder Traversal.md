## 01. Postorder Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/postorder-traversal/1)

### Problem Description

**Task:** Given the root of a Binary Tree, return its Postorder Traversal.

> **Note:** A postorder traversal first visits the left child (including its entire subtree), then visits the right child (including its entire subtree), and finally visits the node itself.

#### Examples

##### Example 1

- **Input:**
```text
root = [19, 10, 8, 11, 13]
```
- **Output:**
```text
[11, 13, 10, 8, 19]Explanation: The postorder traversal of the given binary tree is [11, 13, 10, 8, 19].
```

##### Example 2

- **Input:**
```text
root = [11, 15, N, 7]
```
- **Output:**
```text
[7, 15, 11]Explanation: The postorder traversal of the given binary tree is [7, 15, 11].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 00:44:35
- **Status:** Correct
- **Marks:** 1

```java
/* Structure of Binary Tree Node
class Node {
    int data;
    Node left, right;
    Node(int val){
        data = val;
        left = right = null;
    }
}
*/

class Solution {
    public void dfs(Node root,List<Integer> ans){
            if(root==null) return ;

            dfs(root.left,ans);
            dfs(root.right,ans);
            ans.add(root.data);

        }
    public ArrayList<Integer> postOrder(Node root) {
        // code here
ArrayList<Integer> ans = new ArrayList<>();
        dfs(root,ans);
        return ans;
    }
}
```

*Generated on: 12/11/2026, 12:46:05 AM*