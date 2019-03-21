Link: https://leetcode.com/problems/longest-substring-without-repeating-characters/

### Solution v1: Brute Force
Go through all the sub string, then check if the sub string is all unique charater. Time complexity O(n^3). 
`Time Limit Exceeded`:
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        if (s == null || s.length() == 0) return 0;
        int max = 0;
        for (int i = 0; i < s.length(); i++) {
            for (int j = i; j < s.length(); j++) {
                if (isAllUnique(s, i, j)) {
                    max = Math.max(max, j - i + 1);
                }
            }
        }
        
        return max;
    }
    
    private boolean isAllUnique(String s, int start, int end) {
        Set<Character> set = new HashSet<>();
        for (int i = start; i <= end; i++) {
            if (set.contains(s.charAt(i))) return false;
            set.add(s.charAt(i));
        }
        return true;
        
    }
}
```

### Analysis

Slide window:
```
a b c a b c b b
i    j
```
1. Use HashSet to check is character is already used;
2. If current s[j] exists in set, set.remove(s[i]) & i++;
3. Else, set.add(s[j]) & update max & j++.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        if (s == null || s.length() ==0) {
            return 0;
        }
        int ret = 0;
        
        Set<Character> set = new HashSet<>();
        int i = 0;
        int j = 0;
        while (i < s.length() && j < s.length()) {
            if (!set.contains(s.charAt(j))) {
                set.add(s.charAt(j));
                ret = Math.max(ret, j - i + 1);
                j++;
            } else {
                set.remove(s.charAt(i));
                i++;
            }
        }
        
        return ret;
    }

}
```