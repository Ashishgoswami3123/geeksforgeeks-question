## 01. Histogram Max Rectangular Area

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1)

### Problem Description

**Task:** Given a histogram represented by an array arr[], where each element of the array denotes the height of the bars in the histogram. All bars have the same width of 1 unit.
Find the largest rectangular area possible in the given histogram, where the rectangle can be formed using a number of contiguous bars.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [60, 20, 50, 40, 10, 50, 60]
```
- **Output:**
```text
100
```
- **Explanation:** We get the maximum by picking bars highlighted above in green (50, and 60). The area is computed = 50 * 2 = 100.

##### Example 2

- **Input:**
```text
arr[] = [3, 5, 1, 7, 5, 9]
```
- **Output:**
```text
15
```
- **Explanation:** We get the maximum by picking bars 7, 5 and 9. The area is computed = 5 * 3 = 15.

##### Example 3

- **Input:**
```text
arr[] = [3]
```
- **Output:**
```text
3
```
- **Explanation:** In this example the largest area would be 3 of height 3 and width 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 10:01:55
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public static int getMaxArea(int arr[]) {
    int  n = arr.length;
    int next []= new int[n];
    Stack<Integer> st = new Stack<>();

    next[n-1] = n;
    st.push(n-1);
    for(int i = n-2;i>=0;i--){
        while(st.size()>0 && arr[st.peek()]>=arr[i]) st.pop();
        if(st.size()==0 ) next[i] = n;
        else{
            next[i] = st.peek();
        }
        st.push(i);
    }
    while(st.size()>0 ) st.pop();
    
    int []prev = new int[n];
        prev[0] = -1;
        st.push(0);
        
    for(int i = 1;i<n;i++){
        while(st.size()>0 && arr[st.peek()]>=arr[i]) st.pop();
        if(st.size()==0 ) prev[i] = -1;
        else{
            prev[i] = st.peek();
        }
        st.push(i);
    }
        
    int maxarea = 0; 
     for(int i = 0;i<n;i++){
         int area = arr[i]*(next[i]-prev[i]-1);
         maxarea = Math.max(maxarea,area);
     }
    return maxarea;

        
    }
}
```

*Generated on: 12/7/2026, 10:02:28 AM*