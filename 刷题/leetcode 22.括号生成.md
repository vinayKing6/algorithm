---
tags:
  - 字符串
  - 回溯
  - dfs
  - mid
  - leetcode-hot100
date: 2026-12-08
练习次数: 1
---
# 题目

[22. 括号生成](https://leetcode.cn/problems/generate-parentheses/description/)

给定 n 对括号，生成所有合法的括号字符串。范围为 `1<=n<=8`。

`n=2` 时，答案为 `["(())","()()"]`。`n=3` 时，答案为 `["((()))","(()())","(())()","()(())","()()()"]`，顺序不限。

选题来自 [[手撕/通用算法]]，样本 1 篇提及，也属于 [[LeetCode Hot100]]。

# 思路

从空字符串开始，每一步尝试添加一个左括号或右括号。记录已经使用的左括号数 left、右括号数 right，始终满足 `0<=right<=left<=n`。

- `left<n` 时，还能添加左括号。
- `right<left` 时，有尚未配对的左括号，才能添加右括号。
- 两种括号都用了 n 个时，把当前字符串加入答案。

## 为什么右括号要求 right<left

例如当前是 `"()"`，left=1、right=1，所有左括号都已配对。如果再加右括号，会得到 `"())"`，多出的右括号前面没有左括号能与它配对。以后追加的字符也无法修复这一段。

当前是 `"(("` 时，left=2、right=0，还剩两个左括号等待配对，因此可以加右括号，得到 `"(()"`。

所以仅保证最后左右括号数量相等还不够，每个前缀都必须满足右括号数不超过左括号数。

## n=2 的搜索过程

```text
空串
 └─ (
    ├─ ((
    │  └─ (()
    │     └─ (())  收集答案
    └─ ()
       └─ ()(
          └─ ()()  收集答案
```

在空串处只允许添加左括号。在 `"(("` 处左括号已经用完，只允许添加右括号。在 `"()"` 处左右数量相同，只允许添加左括号。

# C++ 代码

```cpp
class Solution {
private:
    void dfs(int n, int left, int right,
             string& path, vector<string>& answer) {
        if (left == n && right == n) {
            answer.push_back(path);
            return;
        }
        if (left < n) {
            path.push_back('(');
            dfs(n, left + 1, right, path, answer);
            path.pop_back();
        }
        if (right < left) {
            path.push_back(')');
            dfs(n, left, right + 1, path, answer);
            path.pop_back();
        }
    }

public:
    vector<string> generateParenthesis(int n) {
        vector<string> answer;
        string path;
        dfs(n, 0, 0, path, answer);
        return answer;
    }
};
```

设答案个数为第 n 个卡特兰数 C_n，时间 O(n*C_n)，包含每个长度为 2n 的答案复制。递归深度和当前路径长度均为 O(n)，额外空间 O(n)，不计返回结果。

# 易错点

- n 表示括号对数，答案字符串长度为 2n。
- 添加右括号用 `right<left`。相等时再加右括号会使前缀非法。
- 两个分支使用独立的 if。例如只添加了一个左括号且 n=2 时，两种选择都合法，都要搜索。
- 每次递归返回后都要 pop_back，恢复本层进入分支前的路径。
- left、right 按值传递，递归调用中的加一只影响子调用；path 按引用传递，因此要手动撤销。
- 相同的左右括号数量可能对应不同路径，例如 `"(())"` 和 `"()()"`，不能仅根据两个计数用 visited 跳过状态。

# 关联题目

- [[leetcode 46.全排列]]：同样是选择、递归、撤销。全排列用 used 记录哪些元素用过，本题用左右计数判断下一步是否合法。
- [[leetcode 32.最长有效括号]]：同样依赖括号匹配规则，32 在给定字符串中寻找最长合法连续段，本题枚举全部合法字符串。
