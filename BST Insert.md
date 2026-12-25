## 01. BST Insert

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/insert-a-node-in-a-bst/1)

### Problem Description

**Task:** Given a root of Binary Search Tree (BST) and an integer key, insert a new node with value key into the BST. Return the root of the modified tree after the insertion.Note: If the key is already present in the BST, return the root.Examples :Input: root = [2, 1, 3], key = 4

#### Examples

##### Example 1

- **Output:**
```text
[2, 1, 3, N, N, N, 4]
```
- **Explanation:** After inserting the node 4, the new tree will be [2, 1, 3, N, N, N, 4].

##### Example 2

- **Input:**
```text
root = [2, 1, 3, N, N, N, 6], key = 4Output: [2, 1, 3, N, N, N, 6, 4]
```
- **Explanation:** After inserting the node 4, the new tree will be [2, 1, 3, N, N, N, 6, 4].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(h)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 11:23:05
- **Status:** Correct
- **Marks:** 2

```java
/* Structure of a Binary Search Tree node
class Node {
    int data;
    Node left, right;

    Node(int val) {
        data = val;
        left = right = null;
    }
} */

class Solution {
    public Node insert(Node root, int key) {
       attack(root,key);
       return root;
       
        
    }
    public void attack(Node root, int key) {
       if(root==null) return;
      if(root.data==key) return;
       if(root.data<key){
           if(root.right==null) root.right = new Node(key);
           else attack(root.right,  key);
       }
       else{
            if(root.left==null) root.left = new Node(key);
           else attack(root.left,  key);
       }
         
         
       
        
    }
}
```

*Generated on: 12/25/2026, 11:23:31 AM*