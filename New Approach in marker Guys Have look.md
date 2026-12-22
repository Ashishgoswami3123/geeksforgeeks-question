## 01. New Approach in marker Guys Have look

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/inorder-traversal-iterative/1)

### Problem Description

**Task:** Given a binary tree, find the Inorder traversal of the tree without using recursion.ExamplesInput: Output: 4 2 5 1 3

#### Examples

##### Example 1

- **Explanation:** Inorder traversal (Left- > Root- > Right) of the tree is [4, 2, 5, 1, 3].

##### Example 2

- **Input:**
```text
Output: 1 7 10 8 6 10 5 6
```
- **Explanation:** Inorder traversal (Left- > Root- > Right) of the tree is [1, 7, 10, 8, 6, 10, 5, 6].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 08:00:10
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> inOrder(Node root) {
       ArrayList<Integer> ans = new ArrayList<>();
       Stack<Node> st = new Stack<>();
       Node cur = root;
       while(st.size()>0  || cur!=null){
           if(cur!=null){
                    if(cur.left!=null){
                    st.push(cur);
                    cur = cur.left; }
                    else{
                    ans.add(cur.data);
                    cur = cur.right;
                         }}
           else{
               Node top = st.pop();
               ans.add(top.data);
               cur = top.right;
           }
       }
       return ans;
        
    }
}
```

*Generated on: 12/22/2026, 8:00:45 AM*