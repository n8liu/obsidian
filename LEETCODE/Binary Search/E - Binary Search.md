Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, then return its index. Otherwise, return `-1`.

You must write an algorithm with `O(log n)` runtime complexity.

```
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        # split into two halves, check if target is greater or less than middle
        # then shift pointers
        # cuts to O(log n) time, O(1) space

        left = 0
        right = len(nums) - 1

        # -1 3 12
        # 3 5 12
        # 5 9 12
        # 9

        while left <= right:
            mid = (right + left) // 2
            if target > nums[mid]:
                left = mid + 1
            elif target < nums[mid]:
                right = mid - 1
            else:
                return mid
        
        return -1
```

```
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left = 0 # left bound
        right = len(nums) - 1 # right bound
        
        while left <= right:
            mid = (left + right) // 2 # middle index
            
            # Case 1, return the middle index.
            if nums[mid] == target:
                return mid
            # Case 2, discard the smaller half.
            elif nums[mid] < target:
                left = mid + 1                 
            # Case 3, discard the larger half.         
            else:
                right = mid - 1
        
        # If we finish the search without finding target, return -1.
        return -1
```