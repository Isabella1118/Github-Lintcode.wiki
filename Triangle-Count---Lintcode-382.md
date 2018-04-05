Given an array of integers, how many three numbers can be found in the array, so that we can build an triangle whose three edges length is the three numbers that we find?

Example
Given array S = [3,4,6,7], return 3. They are:
[3,4,6]
[3,6,7]
[4,6,7]
Given array S = [4,4,4,4], return 4. They are:
[4(1),4(2),4(3)]
[4(1),4(2),4(4)]
[4(1),4(3),4(4)]
[4(2),4(3),4(4)]

# 三角形两边之和大于第三边：a <= b <= c and a + b > c，最小的两个数之和大于最大的数。
# 和Two Pointers同一个套路。
# 如果暴力枚举Brute Force，则时间复杂度为O(n^3)。用Two Pointers能降到O(n^2)，批量操作。负循环c，看有多少a + b > c。
# 如果l + r > targe则l之后(l+1,l+2...直到r-1)与r之和都会大于target，一共有(r-l)组。
# 如果l + r < target则(r-1,r-2,...)与l之和都小于target那么直接l += 1。

![Lintcode382](https://github.com/Isabella1118/Isabella1118.github.io/blob/gh-pages/382.png)

