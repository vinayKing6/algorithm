---
tags:
  - 数组
  - 回溯
  - dfs
  - mid
  - leetcode-hot100
date: 2026-11-11
练习次数: 2
---
# 题目

[46. 全排列 - 力扣（LeetCode）](https://leetcode.cn/problems/permutations/description/?envType=study-plan-v2&envId=top-100-liked)

给定一个不含重复数字的数组 `nums`，返回所有可能的排列，答案顺序不限。

例如 `[1,2,3]` 的答案有六个：`[1,2,3]、[1,3,2]、[2,1,3]、[2,3,1]、[3,1,2]、[3,2,1]`。

**数据范围：** `1 <= nums.length <= 6`，元素值为 `[-10,10]`，元素互不相同。

选题依据：[[小红书手撕题频率排序_2026-10-30]] 的样本中有 2 篇提及。对应已有 [[AcWing 842. 排列数字]] 的回溯模型。

# 思路

## 1. 把排列想成按顺序填空位

对 `[1,2,3]`，有三个空位：

```text
_ _ _
```

第一个位置可以选任意一个数；选过的数，在同一条排列中不能再用。填满三个位置，就记录一个答案。

用 `path` 保存已经选好的排列前缀，用 `used[i]` 记录当前路径是否已经使用下标 `i` 的元素。

## 2. 回溯就是“尝试一个选择，回来后撤销”

先固定第一个数为 `1`：

```text
选 1：path=[1]
  选 2：path=[1,2]
    选 3：path=[1,2,3]，记录答案
    撤销 3，回到 [1,2]
  撤销 2，回到 [1]
  选 3：path=[1,3]
    选 2：path=[1,3,2]，记录答案
```

如果不撤销选择，下一条分支会继承上一条分支的数字或使用标记，就无法正确枚举。

每次尝试一个数，操作成对出现：

```text
做选择：used[i]=true，path.push_back(nums[i])
递归：继续填下一个位置
撤销：path.pop_back()，used[i]=false
```

`used` 只限制同一个排列内不能重复使用某个位置；撤销后，它可以在其他排列中重新使用。

## 3. 什么情况下记录答案

当 `path.size()==nums.size()`，说明所有位置都已经填好，复制当前路径到答案，然后返回。

复制很重要：后面还会修改 `path` 来尝试别的分支，已经记录的排列需要保留原样。

# 代码：DFS 回溯

```cpp
class Solution {
private:
    void dfs(const vector<int>& nums, vector<bool>& used,
             vector<int>& path, vector<vector<int>>& answer) {
        if (path.size() == nums.size()) {
            answer.push_back(path);
            return;
        }
        for (int i = 0; i < static_cast<int>(nums.size()); i++) {
            if (used[i]) continue;
            used[i] = true;
            path.push_back(nums[i]);
            dfs(nums, used, path, answer);
            path.pop_back();
            used[i] = false;
        }
    }

public:
    vector<vector<int>> permute(vector<int>& nums) {
        vector<vector<int>> answer;
        vector<int> path;
        vector<bool> used(nums.size(), false);
        dfs(nums, used, path, answer);
        return answer;
    }
};
```

时间复杂度：`O(n×n!)`，有 `n!` 个排列，每个答案需要复制 `n` 个数。辅助空间为 `O(n)`，不计保存全部答案的空间；代码不修改输入数组。

# 易错点与关联

- 本题需要输出所有排列，不是只算数量或下一个排列。
- 元素互不相同，不需要额外处理相同值的分支去重。
- `path` 和 `used` 都要撤销，不能只恢复其中一个。
- [[AcWing 842. 排列数字]]：同一模型，原题排列 `1...n`，本题排列给定数组里的值，可以包含负数。
- [[leetcode 31.下一个排列]]：只求当前排列之后的一个排列；本题直接用回溯枚举全部排列。
- [[leetcode 22.括号生成]]：括号生成用左右计数限制选择范围，每次追加字符后也需要递归和撤销。
