# Search insert position

[LeetCode](https://leetcode.com/problems/search-insert-position/) · Easy

- **Ask:** index of target, or where it would be inserted
- **Example:** [1,3,5,6], target 2 → **1**
- **Change:** problem 1, but **return s** at the end instead of −1

Letters: s = start, e = end

```java
int searchInsert(int[] a, int target) {
    int s = 0, e = a.length - 1;
    while (s <= e) {
        int mid = s + (e - s) / 2;
        if (a[mid] == target) return mid;
        if (target < a[mid]) e = mid - 1;
        else s = mid + 1;
    }
    return s; // only change
}
```
