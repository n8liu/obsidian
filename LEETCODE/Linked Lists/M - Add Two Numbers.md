```
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
        sol = ListNode(0) # intiial defualt node
        tail = sol # result pointer
        carry = 0

        while l1 or l2 or carry != 0: # traverse both lists till reaches end of longest list and no carry
            total = carry
            if l1:
                total += l1.val # calculate sum at one iteration/step
                l1 = l1.next
            if l2:
                total += l2.val
                l2 = l2.next
            
            # num = total % 10 # extract last digit
            # carry = total // 10 # carry if sum is 10 or more
            carry, num = divmod(total, 10)
            tail.next = ListNode(num) # new node
            tail = tail.next # add to answer node
        
        return sol.next # returns the pointer at the beginning of the linked list
        # O(max(m, n))
```