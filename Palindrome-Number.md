Link: https://leetcode.com/problems/palindrome-number/

### Solution
```java
class Solution {
    public boolean isPalindrome(int x) {
        if (x < 0) {
            return false;
        }
        if (x < 10) {
            return true;
        }
        
        int max = findMax(x);
        return recur(max, x);
    }
    
    private boolean recur(int max, int x) {
        if (x < 10 && max <= 1) return true; // take care for case 1000021
        int high = x / max;
        int low = x % 10;
        //System.out.println(max);
        return (high == low) && recur(max / 100, (x % max) / 10);
    }
    private int findMax(int x) {
        long ret = 1;
        while (x > 0) {
            ret = ret * 10;
            x = x / 10;
        }
        return (int) (ret / 10);
    }
}
```

Note: some cases need to take care: 1000000001, 100000021. `findMax` the `ret` needs to use long, if use int it will have overflow problem.

### Analysis
We can improve the solution to reverse half part of integer, like `1221`: the first half part is `12` the last half part is `21` the reverse is `12`. We will have first half part `12` = reversed last half part `12`.

