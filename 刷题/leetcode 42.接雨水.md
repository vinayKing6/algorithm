---
tags:
  - 数组
  - 双指针
  - 前后缀最值
  - hard
  - leetcode-hot100
date: 2026-11-08
练习次数: 2
---
# 题目

[42. 接雨水 - 力扣（LeetCode）](https://leetcode.cn/problems/trapping-rain-water/description/?envType=study-plan-v2&envId=top-100-liked)

数组 `height` 表示一排宽度为 `1` 的柱子高度，求下雨后能接住的雨水总量。

| 输入 | 输出 |
| --- | --- |
| `[0,1,0,2,1,0,1,3,2,1,2,1]` | 6 |
| `[4,2,0,3,2,5]` | 9 |

**数据范围：** `1 <= height.length <= 2 * 10^4`，`0 <= height[i] <= 10^5`。

选题依据：[[小红书手撕题频率排序_2026-10-30]] 的样本中有 3 篇提及，当前没有对应笔记。

# 思路一：每个位置的水量由左右最高柱子的较小值决定

## 1. 不只看紧挨着的左右邻居

考虑 `[4,2,0,3,2,5]` 中高度为 `0` 的位置。它左边最高是 `4`，右边最高是 `5`，所以水面最高能到 `4`，这一列装水 `4-0=4`。

右边即使有高度为 `5` 的柱子，也不能让水面升到 `5`，因为会从左边高度为 `4` 的地方流出去。

定义包含当前位置的前后缀最高值：

```text
leftMax[i]  = height[0...i] 的最大值
rightMax[i] = height[i...n-1] 的最大值
```

那么：

```text
第 i 列水量 = min(leftMax[i],rightMax[i]) - height[i]
```

两个最高值都包含当前位置，所以都不低于 `height[i]`，结果不会为负。柱子宽度为 `1`，高度差就是这一列的水量。

## 2. 用 `[4,2,0,3,2,5]` 逐列计算

| 下标 | 柱高 | 左侧最高（含自己） | 右侧最高（含自己） | 水面高度 | 水量 |
| --- | --- | --- | --- | --- | --- |
| 0 | 4 | 4 | 5 | 4 | 0 |
| 1 | 2 | 4 | 5 | 4 | 2 |
| 2 | 0 | 4 | 5 | 4 | 4 |
| 3 | 3 | 4 | 5 | 4 | 1 |
| 4 | 2 | 4 | 5 | 4 | 2 |
| 5 | 5 | 5 | 5 | 5 | 0 |

总水量为 `0+2+4+1+2+0=9`。

前缀从左向右计算，后缀从右向左计算，每个位置只算一次。

# 代码一：前后缀最大值

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();
        vector<int> leftMax(n), rightMax(n);
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = max(leftMax[i - 1], height[i]);
        }
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = max(rightMax[i + 1], height[i]);
        }

        int answer = 0;
        for (int i = 0; i < n; i++) {
            answer += min(leftMax[i], rightMax[i]) - height[i];
        }
        return answer;
    }
};
```

时间复杂度：`O(n)`，辅助空间复杂度：`O(n)`。

# 思路二：双指针，只结算已经确定的一侧

## 1. 为什么可以不保存完整的前后缀数组

从两端向中间走，用 `left、right` 表示还没处理的区间，维护：

- `leftMax`：从左端到当前 `left` 的最高柱子。
- `rightMax`：从当前 `right` 到右端的最高柱子。

每轮先把当前两个端点的高度计入最高值，再比较这两个最高值。

若 `leftMax <= rightMax`，就可以结算当前左端这一列。因为它左边的最高值已经确定，而右边已经找到至少一根不低于 `leftMax` 的柱子。

中间即使还有更高的柱子，也不会改变左端这一列的水面上限：左右较小的一边仍然是 `leftMax`。

因此：

```text
结算左侧：水量 = leftMax - height[left]，然后 left++。
```

反过来，若 `leftMax > rightMax`，右侧的水面上限已经确定为 `rightMax`，结算右侧并让 `right--`。

**不是猜哪边以后会更高，而是只处理已经能确定水量的位置。**

## 2. 主例子的双指针过程

`[4,2,0,3,2,5]` 的右端最高值一开始就是 `5`，所以可以不断从左边结算：

| 当前 left | leftMax | rightMax | 本次增加水量 |
| --- | --- | --- | --- |
| 0 | 4 | 5 | `4-4=0` |
| 1 | 4 | 5 | `4-2=2` |
| 2 | 4 | 5 | `4-0=4` |
| 3 | 4 | 5 | `4-3=1` |
| 4 | 4 | 5 | `4-2=2` |
| 5 | 5 | 5 | `5-5=0` |

如果换成 `[5,0,4]`，最初 `leftMax=5 > rightMax=4`，就先结算右端高度 `4` 的柱子，水量为 `0`；再结算中间的 `0`，水量为 `4`。这时限制水面的就是右边。

# 代码二：双指针

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int left = 0;
        int right = static_cast<int>(height.size()) - 1;
        int leftMax = 0, rightMax = 0;
        int answer = 0;

        while (left <= right) {
            leftMax = max(leftMax, height[left]);
            rightMax = max(rightMax, height[right]);

            if (leftMax <= rightMax) {
                answer += leftMax - height[left];
                left++;
            } else {
                answer += rightMax - height[right];
                right--;
            }
        }

        return answer;
    }
};
```

时间复杂度：`O(n)`，辅助空间复杂度：`O(1)`。两份代码都不修改输入数组。

# 易错点

- 计算水量，不是柱子的总高度，也不是只找一个最大的坑。
- 左右边界看整段的最高值，不只是紧挨着的邻居。
- 水面由左右较低的最高边界限制，不能取二者的最大值。
- 单个柱子、两个柱子、单调上升或下降、所有柱子等高时都不能存水。
- 双指针每个位置只结算一次，不能把左侧与右侧计算重复相加。
- 题目范围内总水量不超过 `20000×100000=2×10^9`，可以用 `int`。

**记忆：每列水面看两边，较低最高减柱高；双指针先结算较低的已知最高边界。**

# 关联题目

- [[AcWing 830. 单调栈]]：本题也可以用单调栈寻找凹槽边界，按层计算水量；这份笔记先掌握前后缀和双指针。与普通相邻比较不同，维护的是可能形成左右边界的柱子下标。
- [[leetcode 15.三数之和]]：都能用左右双指针，但移动依据不同。接雨水结算已知较低边界的一侧，三数之和依靠排序后的和偏大或偏小来缩小搜索范围。
