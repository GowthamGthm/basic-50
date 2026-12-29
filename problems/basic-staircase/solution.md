## Approach

Build each row with an inner loop appending one star at a time. Collect the n rows in order into a list.

## Complexity Analysis

- **Time Complexity:** O(n^2).
- **Space Complexity:** O(n^2).

## Implementation

```python
from typing import List

class Solution:
    def staircase(self, n: int) -> List[str]:
        return ['*' * i for i in range(1, n + 1)]
```

## Java Solution

```java
import java.util.*;
class Solution {
    public List<String> staircase(int n) {
        List<String> rows = new ArrayList<>();
        for (int i = 1; i <= n; i++) {
            StringBuilder sb = new StringBuilder();
            for (int j = 0; j < i; j++) sb.append('*');
            rows.add(sb.toString());
        }
        return rows;
    }

}
```
