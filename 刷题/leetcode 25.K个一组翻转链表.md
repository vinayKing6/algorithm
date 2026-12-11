---
tags:
  - 链表
  - 模拟
  - hard
  - leetcode-hot100
date: 2026-11-08
练习次数: 2
---
# 题目

[25. K 个一组翻转链表 - 力扣（LeetCode）](https://leetcode.cn/problems/reverse-nodes-in-k-group/description/?envType=study-plan-v2&envId=top-100-liked)

把单链表每 `k` 个节点分成一组，各组内部反转。最后不足 `k` 个节点时保持原样。只能修改节点链接，不能交换节点里的值。

| 输入 | 输出 |
| --- | --- |
| `head=[1,2,3,4,5], k=2` | `[2,1,4,3,5]` |
| `head=[1,2,3,4,5], k=3` | `[3,2,1,4,5]` |

**数据范围：** `1 <= k <= 节点数 <= 5000`，节点值为 `[0,1000]`。进阶要求只使用 `O(1)` 额外空间。

选题依据：[[小红书手撕题频率排序_2026-10-30]] 的样本中有 3 篇提及，衔接 [[leetcode 206.反转链表]]。

# 思路

## 1. 先分组，再考虑如何把组接回来

```text
原链表，k=2：[1 → 2] → [3 → 4] → [5]
反转各组后：[2 → 1] → [4 → 3] → [5]
```

这题比反转整条链表多了两个要求：反转前要确认这一组够 `k` 个；反转后要接好前面和后面的链表。

## 2. 用哑节点统一处理第一组

第一组反转会改变头节点。为了和后面各组使用相同逻辑，在头部前放一个辅助节点 `dummy`：

```text
dummy → 1 → 2 → 3 → 4 → 5 → nullptr
```

`groupPrev` 指向“当前组前一个节点”，最初是 `dummy`。

从 `groupPrev` 往后走 `k` 步，找到本组最后一个节点 `kth`。如果途中到达空指针，说明剩下不足一组，直接结束，不能先翻一半再发现不够。

确认一组完整后，记住：

- `oldHead = groupPrev->next`：本组原来的头，反转后会成为尾。
- `groupNext = kth->next`：下一组的起点，不能丢失。

## 3. 只反转本组，遇到 groupNext 就停止

第一组为 `1 → 2`，`groupNext` 是节点 `3`：

```text
groupPrev      oldHead  kth  groupNext
  dummy    →      1  →  2  →   3
```

沿用上一题的三个指针，但让 `prev` 初始指向 `groupNext`，而不是 `nullptr`：

```text
prev = 3，cur = 1
```

这样本组原头反转后，就能直接指向下一段：

| 步骤 | 操作 | 结果 |
| --- | --- | --- |
| 1 | 保存原后继 2，把 `1->next` 改为 prev，即 3 | `1 → 3` |
| 2 | 推进 prev=1、cur=2 | 准备处理 2 |
| 3 | 保存原后继 3，把 `2->next` 改为 prev，即 1 | `2 → 1 → 3` |
| 4 | 推进 prev=2、cur=3，cur 已等于 groupNext | 本组反转结束 |

循环的终点是固定保存下来的 `groupNext`，不是整条链表的末尾。

## 4. 接上前一段，再移动到下一组

本组新头就是原来的 `kth`，让前面的节点指向它：

```cpp
groupPrev->next = kth;
```

此时：

```text
dummy → 2 → 1 → 3 → 4 → 5
```

原头 `oldHead=1` 已经变成本组尾节点，也是下一组之前的节点，所以：

```cpp
groupPrev = oldHead;
```

接下来从节点 `1` 往后找两步，找到第二组末尾 `4`，同样反转 `3、4`。最后只剩节点 `5`，不足两个，保持原样。

# 代码：迭代分组反转

```cpp
// ListNode 由 LeetCode 提供
class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        ListNode dummy(0, head);
        ListNode* groupPrev = &dummy;

        while (true) {
            // 先确认剩下至少 k 个节点
            ListNode* kth = groupPrev;
            for (int step = 0; step < k && kth != nullptr; step++) {
                kth = kth->next;
            }
            if (kth == nullptr) break;

            ListNode* groupNext = kth->next;
            ListNode* oldHead = groupPrev->next;
            ListNode* prev = groupNext;
            ListNode* cur = oldHead;

            // 只反转本组，原头最终会指向下一组
            while (cur != groupNext) {
                ListNode* nextNode = cur->next;
                cur->next = prev;
                prev = cur;
                cur = nextNode;
            }

            groupPrev->next = kth;  // 前段接上本组新头
            groupPrev = oldHead;   // 原头变成尾，准备下一组
        }

        return dummy.next;
    }
};
```

时间复杂度：`O(n)`。每组寻找末尾和反转各走一遍，总体仍然是线性。

辅助空间复杂度：`O(1)`。只有一个哑节点和若干指针，不新建结果链表、不使用递归栈。

# 易错点

- 反转前先数够 `k` 个，不足一组的末尾完全不动。
- 保存 `groupNext`，否则改箭头后可能找不到剩下的链表。
- `prev` 初始为 `groupNext`，使本组新尾自然接回下一段。
- 当前组反转完后，把 `groupPrev` 移到原头 `oldHead`，不是原尾 `kth`。
- 返回 `dummy.next`，不是原来的 `head`；第一组反转会改变头节点。
- `k=1` 时每组只有一个节点，流程仍然正确，链表保持不变。
- 重复值不影响操作，移动的是节点，不能只交换数值来伪造结果。

**记忆：先找组尾，保存后段；组内反向，前后接好；原头变尾，再做下一组。**

# 关联题目

[[leetcode 206.反转链表]]：组内反转完全沿用“先保存后继，再改 next”的操作。本题把停止条件从 `cur==nullptr` 改为 `cur==groupNext`，额外处理每组之前和之后的连接。
