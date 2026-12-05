## 01. Celebrity Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1)

### Problem Description

**Task:** Consider a party being organized by some people. A celebrity is a person who is known to all but does not know anyone at the party. A square matrix mat[][] is used to represent people at the party such that if an element of row i and column j is set to 1 it means i^th person knows j^th person.You need to return index of the celebrity in the party.If the celebrity does not exist, return -1.Note: Follow 0-based indexing.Examples:Input: mat[][] = [[1, 1, 0], [0, 1, 0], [0, 1, 1]]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** Since both the people at the party know each other. Hence none of them is a celebrity person.Input: mat[][] = [[1]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 21:27:04
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int celebrity(int arr[][]) {
        int n = arr.length;
        Stack<Integer> st = new Stack<>();
        for(int i =0;i<n;i++){
            st.push(i);
        }
        while(st.size()>1){
            int a = st.pop();
            int b = st.pop();
            boolean aFlag = true, bFlag = true;
            if(arr[a][b]==1)
                aFlag = false;
            else
                bFlag = false;
            
            if(arr[b][a]==1)
                bFlag = false;
                
            else
                aFlag = false;
            
            if(aFlag) st.push(a);
            if(bFlag) st.push(b);
        }
        if(st.size()==0) return -1;
        int celeb = st.pop();
        for(int j = 0;j<n;j++){
            if(j==celeb) continue;
            if(arr[celeb][j]==1) return -1;
        }
        for(int i = 0;i<n;i++){
            if(i==celeb) continue;
            if(arr[i][celeb]==0) return -1;
        }
        return celeb;
    }
}
```

*Generated on: 12/5/2026, 9:27:44 PM*