## 01. 🌟 C++ || Professional Approach and In-Depth ExplanationIntuition

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/tree-from-postorder-and-inorder/1)

### Problem Description

**Task:** Given two arrays representing the inorder and postorder traversals of a binary tree, your task is to construct the binary tree and return its root.The inorder and postorder traversals contain unique values. Every value present in the postorder traversal is also found in the inorder traversal.Examples:Input: inorder[] = [4, 8, 2, 5, 1, 6, 3, 7], postorder[] = [8, 4, 5, 2, 6, 7, 3, 1]

#### Examples

##### Example 1

- **Output:**
```text
[2, 9, 4, N, 5, 3]
```
- **Explanation:** The resultant binary tree will be:

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 09:42:50
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public Node buildTree(int[] inorder, int[] postorder) {
        int n = postorder.length;
               return build(0,n-1,0,n-1, inorder,postorder);
        
    }
    public static Node build(int poslo,int poshi, int inlo, int inhi,int[] inorder ,int[]postorder ){
        
         if(poslo>poshi) return null;
        int val = postorder[poshi];
        Node root = new Node(val);
        int r = -1;
        for(int i = inlo ;i<=inhi;i++){
            if(inorder[i]==val){
                r = i;
                break;
            }
        }
        int count = r-inlo;
        root.left = build(poslo,poslo+count-1,inlo,r-1,inorder ,postorder);
        root.right = build(poslo+count,poshi-1,r+1,inhi,inorder ,postorder);
      
        return root;
    }
}
```

*Generated on: 12/23/2026, 10:44:16 AM*