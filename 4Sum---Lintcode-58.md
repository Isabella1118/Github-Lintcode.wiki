Given an array S of n integers, are there elements a, b, c, and d in S such that a + b + c + d = target?

Find all unique quadruplets in the array which gives the sum of target.

Example

Given array S = {1 0 -1 0 -2 2}, and target = 0. A solution set is:

(-1, 0, 0, 1)

(-2, -1, 1, 2)

(-2, 0, 0, 2)

**枚举，负循环其中的两个数（i，j），然后用Two Pointers（left，right），left和right的元素之和等于target与i，j元素之和的差。**

![58](https://github.com/Isabella1118/Isabella1118.github.io/blob/gh-pages/58.png)

注意17，20行的范围，18，21行的条件，20，32行的情况，去掉duplicate。

符合要求的数放入一个新建的空list，最后返回那个list。