Given an array S of n integers, find three integers in S such that the sum is closest to a given number, target. Return the sum of the three integers.

Example
For example, given array S = [-1 2 1 -4], and target = 1. 

The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).

Notes：

先排序，然后遍历数组，对于每一个元素，用对撞指针来找有没有和target更近的sum。

**注意closestSum初始化不能是Integer.MAX_VALUE。因为如果碰到-1，算abs的时候就越界了。初始化为ans = None**

![59](https://github.com/Isabella1118/Isabella1118.github.io/blob/gh-pages/Screen%20Shot%202018-04-08%20at%203.45.50%20PM.png)

三个index分别为i，l，r，并且l=i+1。

注意这里第21行的条件中要用到abs()绝对值来判断最近的距离。


