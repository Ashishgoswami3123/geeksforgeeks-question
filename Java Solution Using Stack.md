## 01. Java Solution Using Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/queue-reversal/1)

### Problem Description

**Task:** Given a queue q containing integer elements, your task is to reverse the queue.Examples:Input: q[] = [5, 10, 15, 20, 25]

#### Examples

##### Example 1

- **Output:**
```text
[25, 20, 15, 10, 5]
```
- **Explanation:** After reversing the given elements of the queue, the resultant queue will be 25 20 15 10 5.

##### Example 2

- **Input:**
```text
q[] = [1, 2, 3, 4, 5]
```
- **Output:**
```text
[5, 4, 3, 2, 1]
```
- **Explanation:** After reversing the given elements of the queue, the resultant queue will be 5 4 3 2 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 21:34:15
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public void reverseQueue(Queue<Integer> q) {
        // code here
        Stack<Integer> st = new Stack<>();
                while(q.size()>0){
                  st.push(q.remove());

                }
                while(st.size()>0){
                 q.add(st.pop());

                }
    }
}
```

*Generated on: 12/7/2026, 9:35:27 PM*