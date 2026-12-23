## 01. Preorder to BST

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/preorder-to-postorder4423/1)

### Problem Description

**Task:** Given an array pre[] representing the preorder traversal of a Binary Search Tree. Construct the corresponding BST and return its root.

> **Note:** All node values are distinct.

#### Examples

##### Example 1

- **Input:**
```text
pre[] = [40, 30, 35, 80, 100]
```
- **Output:**
```text
[40, 30, 80, N, 35, N, 100]
```
- **Explanation:** The corresponding BST is:

##### Example 2

- **Input:**
```text
pre[] = [10, 5, 1, 7, 40, 50]
```
- **Output:**
```text
[10, 5, 40, 1, 7, N, 50]Explanation: The corresponding BST is:
```

#### Constraints

- **1.** `1 ≤ n ≤ 10³, n is the size of pre1 ≤ pre[i] ≤ 10⁴`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 10:39:37
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public Node preToBST(int pre[]) {
        int n = pre.length;
        int [] in = Arrays.copyOf(pre,n);
        Arrays.sort(in);
        
         return build(0,n-1,0,n-1, in,pre);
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

*Generated on: 12/23/2026, 10:43:35 AM*