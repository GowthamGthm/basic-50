## Approach

Start a running product at one. Multiply it by every integer from 2 up to n, which builds the factorial step by step.

## Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Implementation

```python
class Solution:
    def factorial(self, n: int) -> int:
        result = 1
        for i in range(2, n + 1):
            result *= i
        return result
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int factorial(int n) {
        int result = 1;
        for (int i = 2; i <= n; i++) result *= i;
        return result;
    }

}
```
