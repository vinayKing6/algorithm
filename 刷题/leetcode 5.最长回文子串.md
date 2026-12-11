---
tags:
  - 字符串
  - 双指针
  - 中心扩展
  - dp
  - 区间dp
  - mid
  - leetcode-hot100
date: 2026-12-06
练习次数: 3
---
# 题目

[5. 最长回文子串 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-palindromic-substring/description/?envType=study-plan-v2&envId=top-100-liked)

给定字符串 `s`，返回其中最长的一段回文子串。回文表示从左到右读、从右到左读都一样；子串要求字符在原串中连续。如果有多个同样长的答案，返回任意一个即可。

**示例：**

| 输入 | 输出 | 说明 |
| --- | --- | --- |
| `"babad"` | `"bab"` 或 `"aba"` | 两者长度都是 3 |
| `"cbbd"` | `"bb"` | 长度为 2 |

**数据范围：** `1 <= s.length <= 1000`，字符串只包含数字和英文字母。比较字符时区分大小写。

# 思路一：中心扩展

## 1. 先看回文串的对称性

```text
奇数长度：a b a      中心是一个字符 b
偶数长度：a b b a    中心是两个 b 之间的空隙
```

从中心向两边看，对称位置的字符必须相等。

因此可以枚举每一个可能的中心，让两个指针 `left、right` 从中心往两边扩展。只要左右字符相同，这段就是回文；一旦不相同，就停止当前中心的扩展。

**为什么遇到不同就能停？** 因为继续向外扩展仍会包含这两个不同的字符，整个区间不可能再成为回文。不能跳过它们，否则找的就是子序列，不是连续子串了。

## 2. 奇数长度：用 `babad` 走一遍

```text
下标：0 1 2 3 4
字符：b a b a d
```

以 `i = 1` 的 `a` 为中心，令 `left = right = 1`：

| 步骤 | `left` | `right` | 比较 | 当前回文 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | `a == a` | `"a"`，长度 1 |
| 2 | 0 | 2 | `b == b` | `"bab"`，长度 3 |
| 3 | -1 | 3 | 左指针越界，停止 | 保留 `"bab"` |

每次匹配成功后，都执行 `left--、right++`，向外多看一层。

再以 `i = 2` 的 `b` 为中心：

```text
[2,2]："b"    回文
[1,3]："aba"  回文
[0,4]：b 和 d 不同，停止
```

这次找到了另一个长度为 `3` 的答案 `"aba"`。只在长度严格变大时更新结果，代码就会保留先找到的 `"bab"`，同样正确。

## 3. 偶数长度：为什么还要检查两个字符之间

如果只令 `left = right = i`，每次长度只能是 `1、3、5……`，会漏掉 `"bb"` 这样的偶数长度回文。

所以每个 `i` 都要再试一次 `left = i、right = i+1`。

用 `"cbbd"` 举例：

```text
下标：0 1 2 3
字符：c b b d
```

从下标 `1、2` 开始：

| 步骤 | `left` | `right` | 比较 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | `b == b` | 找到 `"bb"`，长度 2 |
| 2 | 0 | 3 | `c != d` | 停止，保留 `"bb"` |

如果是 `"abba"`，同样从中间两个 `b` 开始，会先找到 `"bb"`，再向外扩展出 `"abba"`。

## 4. 扫描全部中心，保存最长的一段

每个位置 `i` 都检查两种中心：

```cpp
expand(s, i, i, start, bestLen);      // 奇数长度
expand(s, i, i + 1, start, bestLen);  // 偶数长度
```

任何回文都有以上某一种中心，所以不会漏掉答案。也不需要事先知道哪个中心最好，全部试一遍即可。

匹配成功时，当前区间为 `[left,right]`：

```text
当前长度 = right - left + 1
```

如果它比记录的 `bestLen` 更长，就记录 `start = left` 和新的长度。最后返回 `s.substr(start, bestLen)`，第二个参数是长度，不是右端点。

# 代码一：中心扩展（推荐先理解）

```cpp
class Solution {
private:
    // start、bestLen 通过引用传入，让此函数更新记录的最长区间
    void expand(const string& s, int left, int right,
                int& start, int& bestLen) {
        int n = s.size();
        while (left >= 0 && right < n && s[left] == s[right]) {
            int len = right - left + 1;
            if (len > bestLen) {
                start = left;
                bestLen = len;
            }
            left--;
            right++;
        }
    }

public:
    string longestPalindrome(const string& s) {
        int n = s.size();
        int start = 0;
        int bestLen = 1;  // 本题字符串非空，单个字符一定是回文

        for (int i = 0; i < n; i++) {
            expand(s, i, i, start, bestLen);
            expand(s, i, i + 1, start, bestLen);
        }

        return s.substr(start, bestLen);
    }
};
```

时间复杂度：最坏 `O(n^2)`。例如所有字符都相同时，每个中心都可能扩展很多层。

辅助空间复杂度：`O(1)`，不计最终返回字符串占用的空间。

# 思路二：区间动态规划

## 1. 状态换成“这一整段是不是回文”

定义 **`dp[left][right]` 表示 `s[left...right]` 这一整段连续子串是否为回文**，值为 `true` 或 `false`。

注意这不是“两个前缀的最大长度”，也不是“区间里面能找到多长的回文”。比如 `"abca"` 内部有单字符回文，但 `dp[0][3]` 仍然为 `false`，因为 `"abca"` 整段不是回文。

## 2. 两端相等，而且中间也是回文

对 `"abba"`：

```text
a [bb] a
↑      ↑
两端相同，中间 "bb" 也是回文，所以整段是回文。
```

对 `"abca"`：两端虽然都是 `a`，但中间的 `"bc"` 不是回文，所以整段不是回文。

因此，长度至少为 `3` 时：

```text
dp[left][right] = (s[left] == s[right]) && dp[left+1][right-1]
```

短区间要单独考虑：

- 长度为 `1`：单个字符，一定是回文。
- 长度为 `2`：只看两个字符是否相同，不必再访问中间的空区间。

可以合并为：

```cpp
s[left] == s[right] && (len <= 2 || dp[left + 1][right - 1])
```

## 3. 为什么按长度从短到长计算

大区间要依赖中间的小区间，所以先算长度为 `1`、`2` 的，再算 `3`、`4`……

用 `"abba"` 举例：

| 区间长度 | 判断结果 |
| --- | --- |
| 1 | `"a"、"b"、"b"、"a"` 都是回文 |
| 2 | `"ab"` 不是，`"bb"` 是，`"ba"` 不是 |
| 3 | `"abb"、"bba"` 都不是回文 |
| 4 | 两端 `a == a`，且中间 `dp[1][2]` 即 `"bb"` 已确定为回文，所以 `"abba"` 是回文 |

每次发现回文区间，就尝试更新最长区间的起点和长度，最后返回它。

# 代码二：区间 DP

```cpp
class Solution {
public:
    string longestPalindrome(const string& s) {
        int n = s.size();
        vector<vector<bool>> dp(n, vector<bool>(n, false));
        int start = 0, bestLen = 1;

        for (int len = 1; len <= n; len++) {
            for (int left = 0; left + len <= n; left++) {
                int right = left + len - 1;
                if (s[left] == s[right] &&
                    (len <= 2 || dp[left + 1][right - 1])) {
                    dp[left][right] = true;
                    if (len > bestLen) {
                        start = left;
                        bestLen = len;
                    }
                }
            }
        }

        return s.substr(start, bestLen);
    }
};
```

时间复杂度：`O(n^2)`。

辅助空间复杂度：`O(n^2)`，用于保存各个区间的判断结果。

# 易错点

- 本题返回的是字符串，不是长度，也不是回文的数量。
- 子串必须连续。例如 `"abca"` 的 `"aba"` 是回文子序列，但不是回文子串，不能作为答案。
- 中心扩展必须同时检查 `(i,i)` 和 `(i,i+1)`，否则会漏掉偶数长度回文。
- 访问 `s[left]、s[right]` 前先判断下标范围；最后一个偶数中心的 `right` 会等于 `n`，应直接停止。
- DP 中字符相等仍不一定构成回文，还要判断中间区间。
- 多个最长答案都合法，例如 `"babad"` 返回 `"bab"` 或 `"aba"` 都正确。

**记忆：中心扩展分奇偶，两端相同向外走；区间 DP 看两端，还要看中间。**

# 关联题目

- [[leetcode 1143.最长公共子序列]]：重点区分连续与不连续。上一题允许跳过字符，本题必须保留整段连续字符，不能遇到不匹配就套用“上、左取最大”的前缀转移。
- [[AcWing 282. 石子合并]]：都可以按区间长度从短到长进行 DP。但石子合并枚举分割点，求两段合并的最小代价；本题只看两端字符与中间区间是否为回文，不需要枚举分割点。
- [[leetcode 32.最长有效括号]]：同样寻找连续子串，但条件不同。回文要求对称，括号要求合法配对和嵌套；最长有效括号可定义“必须以当前位置结尾”的一维 DP，或用栈记录未匹配位置与边界。
- [[leetcode 152.乘积最大子数组]]：都要求连续，不能跳过中间元素。回文可用中心扩展或区间 DP；乘积最大子数组维护以当前下标结尾的最大、最小乘积，线性扫描即可。
