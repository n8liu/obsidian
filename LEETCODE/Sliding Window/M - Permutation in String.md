Given two strings s1 and s2, return true if s2 contains a permutation of s1, or false otherwise.

In other words, return true if one of s1's permutations is the substring of s2.

```
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        # slide window of s1 length across until hit one character matching
        # then check if matching is next character by shifting the window
        # O(n) time, O(1) space
        
        k = len(s1)
        # frequency count
        need = {} # s2 dictionary with
        have = {} # s1 dictionary with count

        #  add to have dictionary
        for i in s1:
            need[i] = need.get(i, 0) + 1

        for right, j in enumerate(s2): # enumerate gives index and value
            have[j] = have.get(j, 0) + 1 # add to 
            if right >= k: # if the window is larger then the length of s1
                old = s2[right - k] # removes the left most item in the sliding window
                have[old] -= 1 # minus one count
                if have[old] == 0: # removes from have dictonary if zero
                    del have[old]
            if have == need: # checks if have window equals needs window
                return True
        return False
```

```
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        s1len, s2len = len(s1), len(s2) # store string length

        if s1len > s2len: # quick base case check
            return False
        
        s1_char = [0] * 26 # freq table
        s2_char = [0] * 26 # freq table of current window

        for i in range(s1len): # populates the array
            s1_char[ord(s1[i]) - ord('a')] += 1 # converts letter to unicode
            s2_char[ord(s2[i]) - ord('a')] += 1

        if s1_char == s2_char: #checks if the first window is a match
            return True

        for i in range(s2len - s1len): # s2len - s2len so no out of bounds, slides s1 window across s2
            s2_char[ord(s2[i]) - ord('a')] -= 1 # removes left most character
            s2_char[ord(s2[i + s1len]) - ord('a')] += 1 # add new character from the right

            if s1_char == s2_char: # check if the current window matches s1 frequency, not checking permutation but checking count of each character
                return True
        
        return False
```