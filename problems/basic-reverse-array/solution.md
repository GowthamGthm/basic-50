## Approach

Allocate an answer array of the same length. Copy elements from the back of the input to the front of the answer.

## Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(n).

## Implementation

```python
from typing import List

class Solution:
    def reverseArray(self, nums: List[int]) -> List[int]:
        return nums[::-1]
```

## Java Solution

```java
import java.util.*;
class Solution {
    public int[] reverseArray(int[] nums) {
        int[] ans = new int[nums.length];
        for (int i = 0; i < nums.length; i++) ans[i] = nums[nums.length - 1 - i];
        return ans;
    }

}
```
