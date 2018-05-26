Find K-th largest element in an array.

Example
In array [9,3,2,4,8], the 3rd largest element is 4.

In array [1,2,3,4,5], the 1st largest element is 5, 2nd largest element is 4, 3rd largest element is 3 and etc.

核心思想是每次都要先找一个中枢点Pivot，然后遍历其他所有的数字，像这道题从大往小排的话，就把小于中枢点的数字放到左半边，把大于中枢点的放在右半边，这样中枢点是整个数组中第几大的数字就确定了，虽然左右两部分不一定是完全有序的，但是并不影响本题要求的结果，所以我们求出中枢点的位置，如果正好是k-1，那么直接返回该位置上的数字；如果大于k-1，说明要求的数字在左半部分，更新右边界，再求新的中枢点位置；反之则更新右半部分，求中枢点的位置。
这里使用random.choice()来返回此array的随机项。
注意：choice()是不能直接访问的，需要导入random模块，然后通过random静态对象调用该方法。第一行import random。

Solution：

import random
class Solution:
    # @param {integer[]} nums
    # @param {integer} k
    # @return {integer}
    def kthLargestElement(self, k, nums):
        pivot = random.choice(nums)
        nums1, nums2 = [], []
        for num in nums:
            if num > pivot:
                nums1.append(num)
            elif num < pivot:
                nums2.append(num)
        if k <= len(nums1):
            return self.kthLargestElement(k, nums1)
        if k > len(nums) - len(nums2):
            return self.kthLargestElement(k - (len(nums) - len(nums2)), nums2)
        return pivot