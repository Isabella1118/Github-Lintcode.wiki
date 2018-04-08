Description
Given an array of integers, find how many pairs in the array such that their sum is bigger than a specific target number. Please return the number of pairs.

Example
Given numbers = [2, 7, 11, 15], target = 24. Return 1. (11 + 15 is the only pair)

Notes:

把数组先排序，把此数组变成升序的序列。

然后用two pointers从数组头尾往当中走(i,j)。排序以后的数组是[1, 3, 5, 7, 9]。我们的target是8。

比如当前的指针是这样的[1, 3, 5, 7, 9]。这两个数相加大于target了。说明要和9相加大于target，1已经可以了，那么1右边所有的数加上9都一定会大于target。这样的数有几个呢？有**j - i**个。

和9配对的我们都算过了，那么我们把j往左移动一格开始看[1, 3, 5, 7, 9]。看所有和7相加大于target的数有几个。一看这个1不行，那么试试看1右边的数字(i++)。一看可以[1, 3, 5, 7, 9]。那么和7相加大于target的数字，也有**j - i**个。

两个指针一个只能往左，一个只能往右，一直到相会。这时我们得到所有满足条件的解的个数。

时间复杂度O(nlogn)。

空间复杂度O(1)。