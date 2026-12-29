## Approach

Seed the answer with the first element. Scan the rest of the array, replacing the answer whenever a larger value appears.

## Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Implementation

```python
from typing import List

class Solution:
    def arrayMax(self, nums: List[int]) -> int:
        best = nums[0]
        for x in nums[1:]:
            if x > best:
                best = x
        return best
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int arrayMax(int[] nums) {
        int best = nums[0];
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > best) best = nums[i];
        }
        return best;
    }

}
```
