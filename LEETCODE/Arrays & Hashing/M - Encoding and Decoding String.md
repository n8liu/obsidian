Design an algorithm to encode **a list of strings** to **a string**. The encoded string is then sent over the network and is decoded back to the original list of strings.
```
class Codec:
    # using a delimiter, a character that used to seperate items in list
    # issue: if delimiter is used in the actual text, does not work
    # O(n) time, O(k) space
    # n is total characters, k is number of strings

    def encode(self, strs: List[str]) -> str:
        """Encodes a list of strings to a single string.
        """
        # uses chunk transfer encoding, first list the length of string then delimiter
        # "5/:World equals World"
        encoded = ''
        for s in strs:
            encoded += str(len(s)) + '/:' + s
        return encoded
        

    def decode(self, s: str) -> List[str]:
        """Decodes a single string to a list of strings.
        """
        # decoded by finding character length plus delimter which is + 2 to remove from answer

        decoded = []
        i = 0
        while i < len(s):
            delim = s.find('/:', i)
            length = int(s[i:delim])
            str_ = s[delim + 2 : delim + 2 + length]
            decoded.append(str_)
            i = delim + 2 + length
        return decoded

# Your Codec object will be instantiated and called as such:
# codec = Codec()
# codec.decode(codec.encode(strs))
```

does not work all the time because not all computers are able to use Unicode (both roughly the same speed)

```
class Codec:
    def encode(self, strs: List[str]) -> str:
        """Encodes a list of strings to a single string.
        """

        encoded = ''
        for s in strs:
            encoded += str(len(s)) + "/:" + s # <- create a new string where the digit is the length of string and delmiter is signal of splitting, every delimiter signals to the next delimiter
        return encoded
        

    def decode(self, s: str) -> List[str]:
        """Decodes a single string to a list of strings.
        """

        decoded = []
        i = 0
        while i < len(s):
            delim = s.find('/:', i)
            length = int(s[i:delim])
            string = s[delim+2 : delim+2+length]
            decoded.append(string)
            i = delim + 2 + length
        return decoded
        
        


# Your Codec object will be instantiated and called as such:
# codec = Codec()
# codec.decode(codec.encode(strs))
```