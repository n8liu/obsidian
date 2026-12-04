You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `ith` line are `(i, 0)` and `(i, height[i])`.

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return _the maximum amount of water a container can store_.

**Notice** that you may not slant the container.

```
class Solution:
    def maxArea(self, height: list[int]) -> int:
        # pointer at each end
        # find total water area, keep maximum until end
        # O(n) time
        
        left = 0
        right = len(height) - 1
        maximum = 0

        while left < right:
            total = min(height[left], height[right]) * (right - left)
            if total > maximum:
                maximum = total
            if height[left] < height[right]:
                    left += 1
            else:
                right -= 1
        
        return maximum
```

```
class Solution:
    def maxArea(self, height: List[int]) -> int:
        # two-pointer: start at left and right then calculate the total area to see if its max
        left = 0 # left index
        right = len(height) - 1 # right index

        maxarea = 0 # biggest area

        while left < right: # until both pointers reach eachother
            width = right - left # width is the distance between indexes
            maxarea = max(maxarea, min(height[left], height[right]) * width)
            # maxarea is the max of the current area times the minimum height * width to find which is larger 
            if height[left] <= height[right]: # move the pointer of the shorter height since the area does not decrease but could increase
                left += 1
            else:
                right -= 1
        
        return maxarea
```
