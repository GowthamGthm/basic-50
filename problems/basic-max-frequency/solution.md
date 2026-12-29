## Approach

For every position count how many array entries equal its value with an inner loop. Track the largest such count across all positions.

## Complexity Analysis

- **Time Complexity:** O(n^2).
- **Space Complexity:** O(1).

## Implementation

```python
from typing import List

class Solution:
    def maxFrequency(self, nums: List[int]) -> int:
        return max(nums.count(x) for x in nums)
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int maxFrequency(int[] nums) {
        int best = 1;
        for (int i = 0; i < nums.length; i++) {
            int count = 0;
            for (int j = 0; j < nums.length; j++) {
                if (nums[j] == nums[i]) count++;
            }
            if (count > best) best = count;
        }
        return best;
    }

}
```
