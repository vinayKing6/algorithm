---
tags:
  - 字符串
  - 滑动窗口
  - 哈希表
  - leetcode-hot100
  - 双指针
date: 2026-12-06
练习次数: 1
---
# 题目

[3. 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/)

给定字符串，求不含重复字符的最长连续子串长度。空串返回 0。来自 [[手撕/通用算法]]，样本 1 篇提及。

# 思路

用左右指针维护当前无重复的窗口。右指针每次加入一个字符，哈希表记录每个字符上次出现的位置。如果上一次出现还在窗口内，就把左边界移到那次出现的下一位，再计算窗口长度。

以 `abba` 为例：

| 右下标 | 字符 | 上次下标 | 更新后的左下标 | 当前窗口 |
| --- | --- | --- | --- | --- |
| 0 | a | 无 | 0 | a |
| 1 | b | 无 | 0 | ab |
| 2 | b | 1 | 2 | b |
| 3 | a | 0 | 2 | ba |

读到最后的 a 时，旧 a 在下标 0，已经在窗口外。若直接令左边界等于 `0+1`，窗口会退回到 `bba`。所以要取 `max(left, oldIndex+1)`，让左边界只向右走。答案是 2。

# C++ 代码

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_map<char, int> last;
        int left = 0;
        int answer = 0;
        for (int right = 0; right < (int)s.size(); ++right) {
            auto it = last.find(s[right]);
            if (it != last.end()) {
                left = max(left, it->second + 1);
            }
            last[s[right]] = right;
            answer = max(answer, right - left + 1);
        }
        return answer;
    }
};
```

平均时间 O(n)，额外空间 O(min(n, 字符集大小))。

# 易错点

- 子串的字符在原串中必须连续。
- 先读取上次下标，再写入本次下标。
- 窗口包含左右端点，长度为 `right-left+1`。
- 每轮比较最长长度。例如 `abcaa` 最后只剩一个 a，但答案是 3。

# 关联题目

- [[AcWing 799. 最长连续不重复子序列]]：同一窗口条件，可以用频次表逐步收缩左端，也可以记录上次位置直接跳转。
