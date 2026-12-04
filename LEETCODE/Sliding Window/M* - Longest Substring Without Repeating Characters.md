Given a string `s`, find the length of the **longest** **substring** without duplicate characters.
```
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # sliding window, add to a set until hit a duplicate
        # then remove the left item until no duplicates or length of one
        # keep track of longest
        # O(n)

        longest = 0
        left = 0 # left pointer
        substring = set()

        for right in range(len(s)): # right pointer
            if s[right] not in substring:
                substring.add(s[right]) # add if not in set
                longest = max(longest, right - left + 1) # add to longest count
            else:
                while s[right] in substring: # remove from left until set is unique
                    substring.remove(s[left]) 
                    left += 1 # move left pointer
                substring.add(s[right]) # add one from right then repeat
        return longest
```


```
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # sliding window, if duplicate appears in window drop left until no duplicates
        # using hashset, so checking character is done in O(1) time
        ans = 0

        char = {} # hashset

        i = 0
        for j in range(len(s)): #loop through index of characters
            # j = 0 1 2 3 4
            if s[j] in char: # if character exists or basically a duplicate
                i = max(char[s[j]], i) # move the window left pointer right until no duplicate
            
            ans = max(ans, j - i + 1) # checks if the current length window is bigger than old
            char[s[j]] = j + 1 # add/update character to set plus character index, the reason for this is so i can update instantly to last previous seen of the character
        return ans
```
