You are given a **1-indexed** array of integers `numbers` that is already **sorted in non-decreasing order**.

Find **two** numbers such that they add up to a specific `target` number. Let these two numbers be `numbers[index1]` and `numbers[index2]` where `1 <= index1 < index2 <= numbers.length`.

Return the indices of the two numbers `index1` and `index2` as an integer array `[index1, index2]` of length 2.

The tests are generated such that there is **exactly one solution**. You **may not** use the same element twice.

Your solution must use only constant extra space.
```
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        # two sum, each pointer at each end
        # move left pointer up if sum is too small
        # move right pointer down if sum is too large
        # O(n) time, dependent on length of input

        # incorrect implementation
        # two sum, two pointers next to each other at center
        # then if sum of two numbers is smaller then target move right pointer up
        # if sum of two number is too large move right pointer up if too small move left pointer down
        left = 0
        right = len(numbers) - 1

        while left < right:
            total = numbers[left] + numbers[right]
            if total == target:
                return [left + 1, right + 1]
            elif total < target:
                left += 1
            else:
                right -= 1
        return []
```

```
class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
        # current implementation: similar as previous two sum with a dictionary
        # new implementation: uses the fact that the array is sorted
        # use two pointer: one left and one right
        #               if left + right is greater than targer then move index right down one
        #               if left + right is less than target then move index left up one
        # O(n) time bc traverse list once and O(1) space

        left = 0 # left index
        right = len(numbers) - 1 # right index

        while left < right:
            sum = numbers[left] + numbers[right]

            if sum == target:
                return [left + 1, right + 1] # index added 1
            elif sum < target:
                left += 1
            else:
                right -= 1
        
        return [] # case n/a
```