Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.
```
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        # dictionary
        dict = {}

        # loop one is add s to dict

        # loop two is substract t from s in dict
        # if subtract less than zero return false

        # check if dict values are all zero
        # return true

        if len(s) != len(t):
            return False

        for i in s:
            if i in dict:
                dict[i] = dict[i] + 1
            else:
                dict[i] = 1
        
        for j in t:
            if j in dict:
                if dict[j] - 1 == -1:
                    return False
                else:
                    dict[j] = dict[j] - 1
            else:
                return False
        return True


```

```
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        dict = {} # s dictionary
        
        if len(s) != len(t): # check if characters are not the same length
            return False

        for i in s: # add all items to dict from s
            if i in dict:
                dict[i] = dict[i] + 1
            else:
                dict[i] = 1
        
        for i in t: # check t against s dictionary
            if i in dict:
                dict[i] = dict[i] - 1 # remove one from every dictionary until negative
                if dict[i] == -1:
                    return False
            else:
                return False
        return True # if everything passes then true
```

