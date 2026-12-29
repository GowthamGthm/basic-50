## Approach

Nest two loops so every unordered index pair is visited exactly once. Test each pair's sum against the target and count the matches.

## Complexity Analysis

- **Time Complexity:** O(n^2).
- **Space Complexity:** O(1).

## Implementation

```python
from typing import List

class Solution:
    def countPairs(self, nums: List[int], target: int) -> int:
        count = 0
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):
                if nums[i] + nums[j] == target:
                    count += 1
        return count
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int countPairs(int[] nums, int target) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) count++;
            }
        }
        return count;
    }

}
```
