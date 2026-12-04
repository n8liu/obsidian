Given an integer array `nums`, return `true` if any value appears **at least twice** in the array, and return `false` if every element is distinct.

```
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        num = set()

        for i in nums:
            if i in num:
                return True
            num.add(i)
        return False
        
```
```
class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        dict = {} # create new dictionary
        for i in nums: # loop through all items
            if i in dict: 
                return True
            else:
                dict[i] = 0 # initilize all added numbers to 0
        return False
```
