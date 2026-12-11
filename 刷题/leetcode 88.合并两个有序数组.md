---
tags:
  - 双指针
  - 数组
  - easy
  - 面试经典150
date: 2026-11-05
练习次数: 2
---
# 题目

[88. 合并两个有序数组 - 力扣（LeetCode）](https://leetcode.cn/problems/merge-sorted-array/description/?envType=study-plan-v2&envId=top-interview-150)

给你两个按 **非递减顺序** 排列的整数数组 nums1 和 nums2，另有两个整数 m 和 n ，分别表示 nums1 和 nums2 中的元素数目。

请你 **合并** nums2 到 nums1 中，使合并后的数组同样按 **非递减顺序** 排列。

注意：最终，合并后数组不应由函数返回，而是存储在数组 nums1 中。为了应对这种情况，nums1 的初始长度为 m + n，其中前 m 个元素表示应合并的元素，后 n 个元素为 0 ，应忽略。nums2 的长度为 n 。

## 示例 1

输入：nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3  
输出：[1,2,2,3,5,6]  
解释：需要合并 [1,2,3] 和 [2,5,6] 。合并结果是 [1,2,2,3,5,6] ，其中斜体加粗标注的为 nums1 中的元素。

## 示例 2

输入：nums1 = [1], m = 1, nums2 = [], n = 0  
输出：[1]  
解释：需要合并 [1] 和 [] 。合并结果是 [1] 。

## 示例 3

输入：nums1 = [0], m = 0, nums2 = [1], n = 1  
输出：[1]  
解释：需要合并的数组是 [] 和 [1] 。合并结果是 [1] 。注意，因为 m = 0 ，所以 nums1 中没有元素。nums1 中仅存的 0 仅仅是为了确保合并结果可以顺利存放到 nums1 中。

# 思路

跟归并排序的合并操作一致。原代码通过备份避免覆盖未读取的元素，本次复习补充从后往前写的常数空间方法。

# 代码

```c++
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        // 因为 nums1 的前 m 个元素在合并过程中会被覆盖，
        // 所以先拷贝一份备份，用于读取原始数据
        vector<int> backup1 = nums1;

        // 三个指针：
        // i 指向 backup1（原始 nums1 的有效元素）
        // j 指向 nums2
        // k 指向 nums1 中要写入的位置
        int i = 0, j = 0, k = 0;

        // 同时遍历两个数组，每次取较小的元素放入 nums1
        while (i < m && j < n) {
            int a = backup1[i]; // 从备份中取 nums1 的当前元素
            int b = nums2[j];   // 取 nums2 的当前元素

            if (a <= b) {
                nums1[k++] = a; // 取 a，移动 i 和 k
                i++;
            } else {
                nums1[k++] = b; // 取 b，移动 j 和 k
                j++;
            }
        }

        // 如果 backup1 中还有剩余元素，直接复制到 nums1 尾部
        while (i < m) nums1[k++] = backup1[i++];

        // 如果 nums2 中还有剩余元素，直接复制到 nums1 尾部
        while (j < n) nums1[k++] = nums2[j++];
    }
};
```

# 复习：从后往前写，省去备份数组

如果从前面直接写，较小的 nums2 元素可能覆盖 nums1 尚未读取的有效元素。从后面写则可以先利用尾部的空位。

三个下标：`i=m-1` 指向 nums1 的最后一个有效元素，`j=n-1` 指向 nums2 的末尾，`write=m+n-1` 指向结果的最后一个位置。每次挑较大的放到 write，再移动对应读指针和写指针。

例如 `[1,2,3,0,0,0]` 与 `[2,5,6]`：

| 本次放入 | 写入下标 | nums1 |
| --- | --- | --- |
| 6 | 5 | `[1,2,3,0,0,6]` |
| 5 | 4 | `[1,2,3,0,5,6]` |
| 3 | 3 | `[1,2,3,3,5,6]` |
| nums2 的 2 | 2 | `[1,2,2,3,5,6]` |

此时 nums2 已用完，nums1 前面的 `[1,2]` 本来就在正确位置，不需要再搬动。

为什么不会覆盖未读取元素？只要 nums2 还有元素，写入位置就位于 nums1 尚未读取的部分之后；较大的元素先放到末尾，不会破坏前面还要比较的数据。

```cpp
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        int i = m - 1, j = n - 1;
        int write = m + n - 1;
        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) {
                nums1[write--] = nums1[i--];
            } else {
                nums1[write--] = nums2[j--];
            }
        }
    }
};
```

时间复杂度 `O(m+n)`，辅助空间 `O(1)`。先检查 `i>=0` 再读 nums1[i]；nums1 用完后，将剩余 nums2 写进去。若 nums2 先用完，直接结束。

注意 nums1 后 n 个零只是空位，不能参与初始大小比较；真正的有效长度是 m，不是 nums1.size()。

# 关联题目

[[leetcode 23.合并K个升序链表]]：都从多路有序数据中取出下一个元素。两数组可以从末尾比较较大值原地写入；多链表则用小根堆选最小候选节点，接到结果尾部。
