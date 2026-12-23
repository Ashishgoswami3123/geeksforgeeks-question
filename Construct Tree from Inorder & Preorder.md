## 01. Construct Tree from Inorder & Preorder

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/construct-tree-1/1)

### Problem Description

**Task:** Given two arrays representing the inorder and preorder traversals of a binary tree, construct the binary tree and return its root.Note: The inorder and preorder traversals contain unique values, and every value present in the preorder traversal is also found in the inorder traversal. Examples:Input: inorder[] = [3, 1, 4, 0, 5, 2], preorder[] = [0, 1, 3, 4, 2, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1, 4, 3, 5, N, N, N, 2]Explanation: The tree will look like
```
- **Explanation:** The tree will look likeInput: inorder[] = [2, 5, 4, 1, 3], preorder[] = [1, 4, 5, 2, 3]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 09:18:15
- **Status:** Correct
- **Marks:** 4

```java
/* Structure of a Tree Node
class Node {
    int data;
    Node left, right;

    Node(int val) {
        data = val;
        left = right = null;
    }
} */

class Solution {
    public static Node buildTree(int inorder[], int preorder[]) {
     int n = preorder.length;
         return build(0,n-1,0,n-1, inorder,preorder);
     }
     
     
     public static Node build(int prelo,int prehi, int inlo, int inhi,int[] inorder ,int[]preorder ) {
         if(prelo>prehi) return null;
         int val = preorder[prelo];
        Node root = new Node(val);
         int r = -1;
         for(int i = inlo;i<=inhi;i++){
             if(inorder[i]==val){
                 r = i;
                 break;
             }
         }
         int count = r-inlo;
         root.left = build(prelo+1,prelo+count,inlo,r-1,inorder ,preorder);
         root.right = build(prelo+1+count,prehi,r+1,inhi,inorder ,preorder);
          return root;
     }
    
}
```

*Generated on: 12/23/2026, 9:22:07 AM*