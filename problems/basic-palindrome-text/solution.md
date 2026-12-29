## Approach

Mirror-compare characters from both ends moving inward. The first mismatch proves it is not a palindrome; surviving all pairs proves it is.

## Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Implementation

```python
class Solution:
    def isPalindromeText(self, s: str) -> bool:
        return s == s[::-1]
```

## Java Solution

```java
import java.util.*;
class Solution {
    public boolean isPalindromeText(String s) {
        int n = s.length();
        for (int i = 0; i < n / 2; i++) {
            if (s.charAt(i) != s.charAt(n - 1 - i)) return false;
        }
        return true;
    }

}
```
