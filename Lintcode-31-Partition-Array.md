31. Partition Array
Given an array nums of integers and an int k, partition the array (i.e move the elements in "nums") such that:

All elements < k are moved to the left
All elements >= k are moved to the right
Return the partitioning index, i.e the first index i nums[i] >= k.

Example
If nums = [3,2,2,1] and k=2, a valid answer is 1.

两个指针中的对撞型指针问题。
最外层大while循环，终止条件为两根指针对撞。
内层循环三步：1.左边L若小于k，L右移left++直到发现大于等于k的数，此数应该在右边。2.右边R若大于等于k，R左移R--直到发现小于k的数，此数应该在左边。3.左右边互相交换不应该在该边的数，直到最后停止。

def partitionArray(self, nums, k):
        start, end = 0, len(nums) - 1
        while start <= end:
            while start <= end and nums[start] < k:
                start += 1
            while start <= end and nums[end] >= k:
                end -= 1
            if start <= end:
                nums[start], nums[end] = nums[end], nums[start]
                start += 1
                end -= 1
        return start