# Binary search

[LeetCode](https://leetcode.com/problems/binary-search/) · Easy

- **Ask:** index of target, or −1
- **Example:** [1,3,5,8], target 5 → **2**
- **Idea:** target smaller than a[mid] → go **left**, bigger → go **right**

Letters: s = start, e = end

```java
int search(int[] a, int target) {
    int s = 0, e = a.length - 1;
    while (s <= e) {
        int mid = s + (e - s) / 2;
        if (a[mid] == target) return mid;
        if (target < a[mid]) e = mid - 1; // smaller: go left
        else s = mid + 1;
    }
    return -1;
}
```
