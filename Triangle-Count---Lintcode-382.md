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

分析：

三角形两边之和大于第三边：a <= b <= c and a + b > c，最小的两个数之和大于最大的数。

和Two Pointers同一个套路。

如果暴力枚举Brute Force，则时间复杂度为O(n^3)。用Two Pointers能降到O(n^2)，批量操作。负循环c，看有多少a + b > c。

如果L + R > targe则l之后(L+1,L+2...直到R-1)与R之和都会大于target，一共有(R-L)组。

如果L + R < target则(R-1,R-2,...)与L之和都小于target那么直接L += 1。

![Lintcode382](https://github.com/Isabella1118/Isabella1118.github.io/blob/gh-pages/382.png)

第12行，关于**sorted(S, Reverse=True)**:
sorted(list) function takes a list and returns a new list with those elements in sorted order, the original list 
is not changed. The sorted() function can be customized through optional arguments. The sorted argument reverse=True, e.g. sorted(list, reverse=True), makes it **sort backwards**.
[sorting](https://developers.google.com/edu/python/sorting)

第14行，关于**enumerate()**:
it is a built-in function, will make certain loops a bit clearer. enumerate(thing), where _thing_ is either an iterator or a sequence, returns a iterator that will return **(0, thing[0]), (1, thing[1]), (2, thing[2])**, and so forth.
[enumerate()](https://docs.python.org/2.3/whatsnew/section-enumerate.html)

注意第20行，**sum += j-i**: if edges[i] + edges[j] > longest, then the sums of elements after/greater than i until j-1 and edges[j] are all greater than longest. And there are j-i groups can meet the conditions.
(在此之中, 如果一种start/end/i 符合, 那么从这个[start~end]中, 大于start的都可以, 所以我们count+= end-start.)






