You are given an array `prices` where `prices[i]` is the price of a given stock on the `ith` day.

You want to maximize your profit by choosing a **single day** to buy one stock and choosing a **different day in the future** to sell that stock.

Return _the maximum profit you can achieve from this transaction_. If you cannot achieve any profit, return `0`.

```
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        # start left move right when the current value is the current minimum
        # we traverse once across by checking current value if smaller then previous then change min price
        # then moving forward check if the profit from the current min price is the biggest
        # basically traverse, keep the minimum, then check every number forward for profit then return profit
        # takeaway: check about minimum or maximum options to solve the answer
        # O(n) time, O(n) space

        min = prices[0]
        profit = 0

        for i in prices:
            if i < min:
                min = i
            if profit < (i - min):
                profit = i - min
        return profit

```


```
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        buyprice = prices[0] # check buy price
        profit = 0

        for p in prices:
            if buyprice > p: # checks if buyprice is is too big, want the smaller number
                buyprice = p
            
            profit = max(profit, p - buyprice) # checks if the current max profit is still bigger or the new current price minus the buy price is bigger
        return profit
```