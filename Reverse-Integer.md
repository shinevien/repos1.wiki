Link: https://leetcode.com/problems/reverse-integer/

### Solution v1
```java
class Solution {
    public int reverse(int x) {
        double ret = 0;
        if (x == Integer.MIN_VALUE) {
            return (int) ret;
        }

        int sign = 1;
        if (x < 0) {
            sign = -1;
            x = -x;
        }

        List<Integer> list = new ArrayList<>();
        while (x != 0) {
            list.add(x % 10);
            x = x / 10;
        }

        // Find first not 0
        int i = 0;
        while (i < list.size() && list.get(i) == 0) {
            i++;
        }

        while (i < list.size()) {
            ret = ret * 10 + list.get(i);
            i++;
            if (ret > Integer.MAX_VALUE) {
                return 0;
            }
        }

        return (int) ret * sign;
    }
}
```

### Analysis
1. 32-bit signed integer is [−2^31,  2^31 − 1].In Java, `Integer.MAX_VALUE(0x7fffffff)` and `Integer.MIN_VALUE (0x80000000)`.
2. Can use long or double to keep value bigger than max int.
3. For my solution v1, did not needs to handle "Find first not 0" case.

### Solution v2
```java
class Solution {
    public int reverse(int x) {
        double ret = 0;
        int sign = x > 0 ? 1 : -1;
        x = Math.abs(x);
        while (x > 0) {
            ret = ret * 10 + x % 10;
            x = x / 10;
        }
        
        return ret > Integer.MAX_VALUE ? 0 : sign * (int) ret;
    }
}
```
