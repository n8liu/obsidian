You are given an array of integers `nums` and an integer `target`, return _indices of the two numbers such that they add up to `target`_.

You may assume that each input would have **_exactly_ one solution**, and you may not use the _same_ element twice.

You can return the answer in any order.
```
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        dict = {}
        # add each number plus index to dictionary
        # find the compliment of every number, then check if in dictionary
        # if exists means another number in list combines to the sum of two
        # return index of current and index of value in dictionary
        # O(n) time, O(n) space

        for i in range(len(nums)):
            compliment = target - nums[i]
            # compliment = 9 - 2 = 7
            if compliment in dict:
                return [i, dict[compliment]]
            dict[nums[i]] = i
        return []
```

O(n^2) two searches
O(n) only one sequential search