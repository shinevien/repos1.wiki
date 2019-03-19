Link: https://leetcode.com/problems/add-two-numbers/submissions/

### Solution
```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        if (l1 == null) return l2;
        if (l2 == null) return l1;
        
        ListNode cur1 = l1;
        ListNode cur2 = l2;
        
        int newValue = (cur1.val + cur2.val) % 10;
        int nextValue = (cur1.val + cur2.val) / 10;
        ListNode newHead = new ListNode(newValue);
        ListNode newCur = newHead;
        while (cur1.next != null && cur2.next != null) {
            cur1 = cur1.next;
            cur2 = cur2.next;
            newValue = (cur1.val + cur2.val + nextValue) % 10;
            nextValue = (cur1.val + cur2.val + nextValue) / 10;
            ListNode newNode = new ListNode(newValue);
            newCur.next = newNode;
            newCur = newNode;
        }
        
        ListNode left = cur1.next == null ? cur2 : cur1;
        
        while (left.next != null) {
            left = left.next;
            newValue = (left.val + nextValue) % 10;
            nextValue = (left.val + nextValue) / 10;
            ListNode newNode = new ListNode(newValue);
            newCur.next = newNode;
            newCur = newNode;
        }
        
        if (nextValue != 0) { // Handle decade case
            ListNode newNode = new ListNode(nextValue);
            newCur.next = newNode;
            newCur = newNode;
        }
        
        return newHead;
    }
}
```

### Analysis
1. Handle l1 or l2 is empty case.
2. Handle length of l1 and l2 is not the same case.
3. Handle result list is longer then both l1 and l2 case, like l1:[5], l2:[5].