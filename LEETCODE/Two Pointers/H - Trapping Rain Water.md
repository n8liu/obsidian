Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.
```
class Solution:
    def trap(self, height: list[int]) -> int:
        # two pointers, one at each end
        # water trapped depended on shortest wall of two pointers
        # check current space and the maximum to the left and maximum to the right
        # basically traverse until tallest wall found from each end then current space check both walls then maximum water for that space is the smallest height from ends minus the current height
        # ex: if height 1 and maximum from left is 2 and right is 3 then max water hold is 2 minus 1 = 1 water
        # repeat until both ends meet in the middle
        # O(n) time, O(1) space
        total = 0
        left = 0
        right = len(height) - 1

        leftm = 0
        rightm = 0

        while left < right:
            leftm = max(leftm, height[left])
            rightm = max(rightm, height[right])
            if leftm < rightm:
                total += leftm - height[left]
                left += 1
            else:
                total += rightm - height[right]
                right -= 1
        
        return total
```

```
class Solution:
    def trap(self, height: List[int]) -> int:
        left, right = 0, len(height) - 1 # index
        ans = 0 # total water
        leftmax, rightmax = 0, 0

        while left < right: #until pointer touch
            if height[left] < height[right]: # height of left wall is less than height of right wall
                leftmax = max(leftmax, height[left]) # save the bigger wall to the left side max
                ans += leftmax - height[left]
                # left max is the biggest wall of the right so no water overflows minus the height of the left
                print(ans)
                left += 1
            else: # case two
                rightmax = max(rightmax, height[right])
                ans += rightmax - height[right]
                right -= 1
        return ans
```