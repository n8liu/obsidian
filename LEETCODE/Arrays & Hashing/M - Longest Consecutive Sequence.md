Given an unsorted array of integers `nums`, return _the length of the longest consecutive elements sequence._

You must write an algorithm that runs in `O(n)` time.
```
class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        # the reasons O(n) time is due to sets lookup time is O(1)
        # O(n) time
        streak = 0 # keep track of longest streak
        num_set = set(nums) # create a unique element list

        for i in num_set: # loop through all numbers once O(n)
            if i - 1 not in num_set: # checks for duplicate runs
                currnum = i
                currstreak = 1

                while currnum + 1 in num_set: # check if next number is inside the list
                    currnum += 1
                    currstreak += 1
            
                streak = max(streak, currstreak) # check if current subsequence is the largest
        
        return streak
```