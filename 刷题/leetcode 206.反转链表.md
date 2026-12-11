---
tags:
  - 链表
  - 双指针
  - 递归
  - easy
  - leetcode-hot100
date: 2026-12-08
练习次数: 3
---
# 题目

[206. 反转链表 - 力扣（LeetCode）](https://leetcode.cn/problems/reverse-linked-list/description/?envType=study-plan-v2&envId=top-100-liked)

给定单链表头节点 `head`，反转节点间的链接方向，返回反转后的新头节点。

| 输入 | 输出 |
| --- | --- |
| `[1,2,3,4,5]` | `[5,4,3,2,1]` |
| `[1,2]` | `[2,1]` |
| `[]` | `[]` |

**数据范围：** 节点数为 `[0,5000]`，节点值为 `[-5000,5000]`。题目进阶要求理解迭代和递归两种方法。

本次选题依据：[[小红书手撕题频率排序_2026-10-30]] 中，该题被样本中的 4 篇笔记提及，当前链表笔记主要涉及 LRU 的双向链表，补充这道单链表基础题。

# 思路一：迭代，逐个把箭头反过来

## 1. 不是交换数值，而是改变 next

```text
原链表：1 → 2 → 3 → nullptr
反转后：3 → 2 → 1 → nullptr
```

节点本身和值都可以保持不变，只需要修改它们的 `next` 指针。最后原来的尾节点 `3` 变成新头节点。

## 2. 三个指针各自负责什么

- `prev`：已经反转好的那一段的头节点，初始为 `nullptr`。
- `cur`：本轮要处理的节点，初始为 `head`。
- `nextNode`：先保存 `cur` 原来的后继，以免改箭头之后找不到剩余链表。

每轮四步：

```cpp
ListNode* nextNode = cur->next;  // 1. 记住原来的后继
cur->next = prev;               // 2. 当前箭头反向
prev = cur;                    // 3. 反转好的头节点向前推进
cur = nextNode;                // 4. 处理原链表的下一个节点
```

**必须先保存后继，再改 `cur->next`。** 改完后它已经指向前面的节点，不再能带你找到后面那段。

## 3. 用 `1 → 2 → 3` 逐轮模拟

| 时刻 | 已反转部分（从 prev 出发） | 未处理部分（从 cur 出发） |
| --- | --- | --- |
| 初始 | 空 | `1 → 2 → 3 → nullptr` |
| 第 1 轮后 | `1 → nullptr` | `2 → 3 → nullptr` |
| 第 2 轮后 | `2 → 1 → nullptr` | `3 → nullptr` |
| 第 3 轮后 | `3 → 2 → 1 → nullptr` | 空 |

例如第 2 轮，`prev` 是节点 `1`，`cur` 是节点 `2`：先保存节点 `3`，再把 `2->next` 改为节点 `1`，最后让 `prev` 指向 `2`、`cur` 指向 `3`。

当 `cur==nullptr`，所有节点都处理完，`prev` 就是新头节点，返回它。

# 代码一：迭代（优先掌握）

```cpp
// ListNode 由 LeetCode 提供，包含 val 和 next
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = nullptr;
        ListNode* cur = head;

        while (cur != nullptr) {
            ListNode* nextNode = cur->next;
            cur->next = prev;
            prev = cur;
            cur = nextNode;
        }

        return prev;
    }
};
```

时间复杂度：`O(n)`，辅助空间复杂度：`O(1)`。直接修改原链表，不新建节点。

# 思路二：递归，先反转后面，再把自己接到末尾

## 1. 假设后面已经反转好了

对 `1 → 2 → 3`，先递归反转从 `2` 开始的后半段，得到新头节点 `3`：

```text
newHead：3 → 2 → nullptr
当前 head 是节点 1，它的 next 仍指向节点 2。
```

这时要让原来的后继 `2` 指回 `1`：

```cpp
head->next->next = head;
```

逐步读这句：`head` 是 `1`，`head->next` 是 `2`，所以它是在设置 `2->next=1`。

然后断开 `1` 原来指向 `2` 的箭头：

```cpp
head->next = nullptr;
```

否则就会留下 `1 → 2 → 1` 的环。

最终链表是 `3 → 2 → 1 → nullptr`，始终返回递归传回来的 `newHead`，不是当前 `head`。

## 2. 递归什么时候停止

空链表直接返回 `nullptr`；只有一个节点时，它本身就是反转后的头节点。这两个情况也保证后面的指针访问合法。

# 代码二：递归

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        if (head == nullptr || head->next == nullptr) {
            return head;
        }

        ListNode* newHead = reverseList(head->next);
        head->next->next = head;
        head->next = nullptr;
        return newHead;
    }
};
```

时间复杂度：`O(n)`，辅助空间复杂度：`O(n)`，来自递归调用栈。它虽然没有新建节点，但不能写成常数空间。

# 易错点

- 迭代先保存 `cur->next`，再修改它，不能把剩下的链表弄丢。
- 迭代结束返回 `prev`；此时 `cur` 已经是 `nullptr`。
- 不需要在循环里创建新节点或复制数值。
- 递归完成后要断开旧箭头，否则可能成环。
- 递归返回后半段的新头 `newHead`，不是当前节点。
- 空链表、单节点、重复值都不需要特殊调整，按上述流程处理即可。

**记忆：迭代先存后继再反向；递归先反后半段，再接自己并断旧链。**

# 关联题目

- [[leetcode 146.LRU缓存]]：都要手动修改节点链接。LRU 维护双向链表，删除、插入时要同步更新前后两个方向；本题是单链表，只有 `next`，通过保存后继防止断链。可以共同练习“改指针前先想清楚哪些节点还需要访问”。
- [[leetcode 25.K个一组翻转链表]]：在本题基础上按组反转，先确认本组有 k 个节点，保存下一段起点，反转时到组后边界停止，再接回前段。原组头反转成尾，也是下一组的前驱。
- [[leetcode 23.合并K个升序链表]]：复用原节点，把堆中取出的最小节点逐个接到结果尾部。修改链接前先保留后继候选，与反转时先存后继的原则相同。
