## Approach

Find the overall maximum in one pass. In a second pass track the largest value that is still smaller than that maximum.

## Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Implementation

```python
from typing import List

class Solution:
    def secondLargest(self, nums: List[int]) -> int:
        mx = max(nums)
        return max(x for x in nums if x < mx)
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int secondLargest(int[] nums) {
        int max = nums[0];
        for (int x : nums) if (x > max) max = x;
        int second = Integer.MIN_VALUE;
        for (int x : nums) {
            if (x < max && x > second) second = x;
        }
        return second;
    }

}
```
