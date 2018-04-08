Given an array nums of n integers, find two integers in nums such that the sum is closest to a given number, target.
Return the difference between the sum of the two integers and the target.

Example
Given array nums = [-1, 2, 1, -4], and target = 4.
The minimum difference is 1. (4 - (2 + 1) = 1).

Notes:

这个Two Pointers套路的题就是先排序。

排完从两边往当中走。

**当我们发现sum < target，说明要再大一点会更接近target。那么往右走。**

**反之当sum > target，说明要再小一点会更接近target。那么往左走。**

注意这里要**给diff一个范围，0x7FFFFFFF**。

每个十六进制数4bit，因此8位16进制是4个字节，刚好是一个int整型。

F的二进制码为 1111。

7的二进制码为 0111。

这样一来，整个整数 0x7FFFFFFF 的二进制表示就是除了首位是 0，其余都是1。

就是说，这是最大的整型数 int（因为第一位是符号位，0 表示他是正数）。

用 INT_MAX 常量可以替代这个值。
