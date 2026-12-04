Koko loves to eat bananas. There are `n` piles of bananas, the `ith` pile has `piles[i]` bananas. The guards have gone and will come back in `h` hours.

Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses some pile of bananas and eats `k` bananas from that pile. If the pile has less than `k` bananas, she eats all of them instead and will not eat any more bananas during this hour.

Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.

Return the **minimum** integer `k` such that she can eat all the bananas **within** `h` hours.
```
class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        # brute force add all items sum then find average?
        # find minimum integer to eat bananas whole per hour
        
        # initial thought is take hours then how many piles gives average hours spent per pile

        # binary search by taking min and max find middle test then try again until less than or equal k hours
        # O(n log m) time, O(1) space
        # [3, 6, 7, 11]

        left = 0
        right = max(piles)

        while left < right:
            speed = (left + right) // 2 # not the index
            if speed == 0:
                return 1

            total = 0
            for j in piles:
                total += math.ceil(j / speed)
            if total <= h:
                right = speed # since when we move search, we want to be exclusive of ends
            else:
                left = speed + 1 
        return left
```

```
class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        def calculate_hours(k):
            hours = 0

            for pile in piles:
                hours += ceil(pile / k)
            
            return hours

        left = 1
        right = max(piles)
        ans = max(piles)
        while left <= right:
            mid = (right+left) // 2

            if calculate_hours(mid) > h:
                left = mid + 1
            else:
                ans = mid
                right = mid -1
        return ans
```