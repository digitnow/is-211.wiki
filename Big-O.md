# Analysis of algorithms
Given an algorithm, we want to determine its performance characteristics.

## Example
```java
public class BigO {
    public static void foo(int n) {
        // Example of an algorithm
        if (n <= 1) return;
        foo(n - 1);
    }
}
```
Analysis: We start with n = 4, check if n is less or equal to 1, and call the function foo(int) recursively again. So it continues 5 - 4 - 3 - 2- 1 until the condition is satisfied and the subroutine ends. Function is called 5 times and time complexity will be O(n), that means that if we are doing the experiment with another initial value, for example, 28903, the time complexity will be O(28903). 
Space complexity is also O(n) since we have to use a data structure (stack) to keep preliminary results in memory.