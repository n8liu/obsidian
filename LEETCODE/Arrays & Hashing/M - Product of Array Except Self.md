Given an integer array `nums`, return _an array_ `answer` _such that_ `answer[i]` _is equal to the product of all the elements of_ `nums` _except_ `nums[i]`.

The product of any prefix or suffix of `nums` is **guaranteed** to fit in a **32-bit** integer.

You must write an algorithm that runs in `O(n)` time and without using the division operation.
```
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        # only needs two passes
        # O(n) time, did not solve correctly
        result = [1] * len(nums) # initialize with ones

        forward = 1 # forward direction, sum of prefix
        for i in range(0, len(nums)):
            result[i] = forward
            # take the current value and multiply by previous value at default is one
            forward *= nums[i] 
            # take the current value, ex 1, then multiply by the value of index which is 1 then skip to 2 after one loop and forward changes to 1 * 2 then 1 * 2 * 3
        
        backward = 1 # backward direction, the sum of suffix
        for i in range(len(nums) - 1, -1, -1): # move backwards minus one index
            result[i] *= backward
            backward *= nums[i]
            # [1, 1, 2, 6]
            # [1 * 2 * 3 * 4, 1 * 3 * 4, 2 * 4 (right is 4), 6 * 1]

        return result
```


```
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        # thinking: keep track of previous multiplcations
        #           current thinking implementation is n^2

        # breaking the problem down, we want all values multiplied to the left and right of current number

        # initilize array with values because unable to access array with no values
        combine = [0] * len(nums) # answer array of combining the left and right side

        combine[0] = 1
        for i in range(1, len(nums)):
            combine[i] = nums[i - 1] * combine[i - 1] #combine all values of left side into the array first
        
        right = 1
        for i in reversed(range(len(nums))): # all values on the right side multiply into the combined array
            combine[i] = combine[i] * right
            right *= nums[i]
        
        return combine
```