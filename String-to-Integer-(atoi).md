Link: https://leetcode.com/submissions/detail/216289795/

### Solution v1
```java
class Solution {
    public int myAtoi(String str) {
        long ret = 0;
        if (str.length() == 0) {
            return 0;
        }
        
        int sign = 1;
        boolean isSign = false;
        boolean isBegin = false;
        int i = 0;
        for (i = 0; i < str.length(); i++) {
            if (!isBegin && str.charAt(i) == ' ') {
                continue;
            }
            if (str.charAt(i)== '+') {
                if (!isSign && !isBegin) {
                    isSign = true;
                    isBegin = true;
                    continue;
                } else {
                    break;
                }
                
            }
            if (str.charAt(i) == '-') {
                if (!isSign && !isBegin) {
                    isSign = true;
                    sign = -1;
                    isBegin = true;
                    continue;
                } else {
                    break;
                }
            }
            if (str.charAt(i) >= '0' && str.charAt(i) <= '9') {
                isBegin = true;
                ret = ret * 10 + str.charAt(i) - '0';
                if ( (sign * ret) >= Integer.MAX_VALUE) {
                    return Integer.MAX_VALUE;
                }
                if ((sign * ret) <= Integer.MIN_VALUE ) {
                    return Integer.MIN_VALUE;
                }
                continue;
            }
            break;
        }
        
        return (int) (sign * ret);
    }
}
```

### Analysis
My first solution is a little complex. We can simplify with below steps:
1. Find beginning of not whitespace
2. Find sign + / -
3. Handle '0' to '9'

### Solution v2
```java
class Solution {
    public int myAtoi(String str) {
        long ret = 0;
        int i = 0;
        int sign = 1;
        while (i < str.length() && str.charAt(i) == ' ') {
            i++;
        }
        if (i < str.length() && (str.charAt(i) == '+' || str.charAt(i) == '-')) {
            sign = str.charAt(i) == '+' ? 1 : -1;
            i++;
        }
        
        while (i < str.length() &&  str.charAt(i) >= '0' && str.charAt(i) <= '9') {
            ret = ret * 10 + str.charAt(i) - '0';
            if ((ret * sign) >= Integer.MAX_VALUE) return Integer.MAX_VALUE;
            if ((ret * sign) <= Integer.MIN_VALUE) return Integer.MIN_VALUE;
            i++;
        }
        
        return (int) (sign * ret);
    }
}
```
Note: need to take care of string index out of range issue.
