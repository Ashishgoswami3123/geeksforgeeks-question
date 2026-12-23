## 01. O(n) : ) Time Complexity

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/construct-bst-from-post-order/1)

### Problem Description

**Task:** Given postorder traversal of a Binary Search Tree, you need to construct a BST from postorder traversal. The output will be inorder traversal of the constructed BST.

#### Examples

##### Example 1

- **Input:**
```text
post[] = [1, 7, 5, 50, 40, 10]
```
- **Output:**
```text
[1, 5, 7, 10, 40, 50] The BST for the given post order traversal is: Thus the inorder traversal of BST is: 1 5 7 10 40 50.
```

##### Example 2

- **Input:**
```text
post[] = [2, 1, 3, 5]
```
- **Output:**
```text
[1, 2, 3, 5] The BST for the given post order traversal is:
```

#### Constraints

- **1.** `1 ≤ n ≤ 10⁵ , n is the number of nodes in BST`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 10:43:05
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    Node constructTree(int[] post) {
    int n = post.length;
    int [] in = Arrays.copyOf(post,n);
    Arrays.sort(in);
    return build(0,n-1,0,n-1, in,post);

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

*Generated on: 12/23/2026, 10:45:03 AM*