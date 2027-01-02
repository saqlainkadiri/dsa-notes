# First occurrence

[LeetCode](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) · Medium

- **Example:** [1,3,3,3,5], target 3 → **1**
- **Change:** when found, save it and **go left** (e = mid − 1)

Letters: s = start, e = end

```java
int firstOccurrence(int[] a, int target) {
    int s = 0, e = a.length - 1, res = -1;
    while (s <= e) {
        int mid = s + (e - s) / 2;
        if (a[mid] == target) {
            res = mid;
            e = mid - 1; // keep going left
        } else if (target < a[mid]) e = mid - 1;
        else s = mid + 1;
    }
    return res;
}
```
