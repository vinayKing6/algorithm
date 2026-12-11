---
tags:
  - 哈希表
  - 链表
  - mid
  - 模拟
  - leetcode-hot100
  - 双向链表
date: 2026-11-09
练习次数: 3
---
# 题目

https://leetcode.cn/problems/lru-cache/description/?envType=study-plan-v2&envId=top-100-liked

请你设计并实现一个满足  [LRU (最近最少使用) 缓存](https://baike.baidu.com/item/LRU) 约束的数据结构。

实现 `LRUCache` 类：

- `LRUCache(int capacity)` 以 **正整数** 作为容量 `capacity` 初始化 LRU 缓存
- `int get(int key)` 如果关键字 `key` 存在于缓存中，则返回关键字的值，否则返回 `-1` 。
- `void put(int key, int value)` 如果关键字 `key` 已经存在，则变更其数据值 `value` ；如果不存在，则向缓存中插入该组 `key-value` 。如果插入操作导致关键字数量超过 `capacity` ，则应该 **逐出** 最久未使用的关键字。

函数 `get` 和 `put` 必须以 `O(1)` 的平均时间复杂度运行。

**示例：**

**输入**
\["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"\]
\[[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]\]
**输出**
\[null, null, null, 1, null, -1, null, -1, 3, 4\]

**解释**
LRUCache lRUCache = new LRUCache(2);
lRUCache.put(1, 1); // 缓存是 {1=1}
lRUCache.put(2, 2); // 缓存是 {1=1, 2=2}
lRUCache.get(1);    // 返回 1
lRUCache.put(3, 3); // 该操作会使得关键字 2 作废，缓存是 {1=1, 3=3}
lRUCache.get(2);    // 返回 -1 (未找到)
lRUCache.put(4, 4); // 该操作会使得关键字 1 作废，缓存是 {4=4, 3=3}
lRUCache.get(1);    // 返回 -1 (未找到)
lRUCache.get(3);    // 返回 3
lRUCache.get(4);    // 返回 4

# 思路

LRU 缓存机制可以通过哈希表辅以双向链表实现，我们用一个哈希表和一个双向链表维护所有在缓存中的键值对。

双向链表按照被使用的顺序存储了这些键值对，靠近头部的键值对是最近使用的，而靠近尾部的键值对是最久未使用的。

哈希表即为普通的哈希映射（HashMap），通过缓存数据的键映射到其在双向链表中的位置。

这样以来，我们首先使用哈希表进行定位，找出缓存项在双向链表中的位置，随后将其移动到双向链表的头部，即可在 O(1) 的时间内完成 get 或者 put 操作。具体的方法如下：

对于 get 操作，首先判断 key 是否存在：

如果 key 不存在，则返回 −1；

如果 key 存在，则 key 对应的节点是最近被使用的节点。通过哈希表定位到该节点在双向链表中的位置，并将其移动到双向链表的头部，最后返回该节点的值。

对于 put 操作，首先判断 key 是否存在：

如果 key 不存在，使用 key 和 value 创建一个新的节点，在双向链表的头部添加该节点，并将 key 和该节点添加进哈希表中。然后判断双向链表的节点数是否超出容量，如果超出容量，则删除双向链表的尾部节点，并删除哈希表中对应的项；

如果 key 存在，则与 get 操作类似，先通过哈希表定位，再将对应的节点的值更新为 value，并将该节点移到双向链表的头部。

上述各项操作中，访问哈希表的时间复杂度为 O(1)，在双向链表的头部添加节点、在双向链表的尾部删除节点的复杂度也为 O(1)。而将一个节点移到双向链表的头部，可以分成「删除该节点」和「在双向链表的头部添加节点」两步操作，都可以在 O(1) 时间内完成。

![[Pasted image 20260725201145.png]]
![[Pasted image 20260725201211.png]]
![[Pasted image 20260725201219.png]]

# 代码

```cpp
// ================== 双向链表节点 ==================
// 节点中同时存 key 和 value：
//   - value 用于 get() 直接返回
//   - key 用于淘汰时同步删除哈希表中的映射（否则 hashmap 里残留失效指针）
struct Dlist {
    int key, value;
    Dlist *pre;
    Dlist *next;

    // 默认构造函数：用于创建 head / tail 哨兵节点
    Dlist() {
        key = value = 0;
        pre = next = nullptr;
    }

    // 带参构造函数：用于创建真实数据节点
    Dlist(int key, int value) {
        this->key = key;
        this->value = value;
        pre = next = nullptr;
    }
};

class LRUCache {
private:
    int capacity;                  // 缓存容量上限
    int size;                      // 当前缓存元素个数
    Dlist *head;                   // 哨兵头（最近使用的元素插在 head 之后）
    Dlist *tail;                   // 哨兵尾（最久未使用的元素在 tail 之前）
    unordered_map<int, Dlist*> cache;  // key -> 链表节点指针，O(1) 定位

public:
    // 构造：建立空的双向链表（只有 head 和 tail 两个哨兵）
    LRUCache(int capacity) {
        this->capacity = capacity;
        size = 0;
        head = new Dlist();
        tail = new Dlist();
        head->next = tail;   // head -> tail
        tail->pre = head;    // head <- tail
    }

    // get：命中则把节点移动到头部（标记为最近使用），返回 value
    int get(int key) {
        if (!cache.count(key)) return -1;     // 未命中
        Dlist *node = cache[key];
        moveToHead(node);                     // 访问即刷新"最近使用"
        return node->value;
    }

    // put：存在则更新+移到头部；不存在则插入头部，超容则淘汰尾部
    void put(int key, int value) {
        if (cache.count(key)) {
            // 情况一：key 已存在，更新 value 并刷新使用顺序
            Dlist *node = cache[key];
            node->value = value;
            moveToHead(node);
        } else {
            // 情况二：key 不存在，新建节点并插入到链表头部
            Dlist *node = new Dlist(key, value);
            cache[key] = node;     // 哈希表登记
            addToHead(node);       // 链表头插
            size++;
            // 超出容量：淘汰最久未使用（链表尾部的真实节点）
            if (size > capacity) {
                Dlist *deNode = removeTail(); // 注意：removeTail 内已 size--
                cache.erase(deNode->key);     // 同步抹掉哈希表里的 key
                delete deNode;                // 释放节点内存
            }
        }
    }

    // 在 head 之后插入新节点
    //   操作前：head <-> A
    //   操作后：head <-> node <-> A
    void addToHead(Dlist *node) {
        head->next->pre = node;   // A.pre = node
        node->next = head->next;  // node.next = A
        node->pre = head;         // node.pre = head
        head->next = node;        // head.next = node
    }

    // 把任意节点从链表中摘除（不释放内存）
    //   操作前：... <-> pre <-> node <-> nxt <-> ...
    //   操作后：... <-> pre <-> nxt <-> ...
    void removeNode(Dlist *node) {
        node->next->pre = node->pre;  // nxt.pre = pre
        node->pre->next = node->next;  // pre.next = nxt
    }

    // 移动节点到头部 = 先摘除 + 再头插
    void moveToHead(Dlist *node) {
        removeNode(node);
        addToHead(node);
    }

    // 移除并返回 tail 前的真实节点（最久未使用）
    Dlist* removeTail() {
        Dlist *node = tail->pre;       // 待淘汰节点
        tail->pre = node->pre;         // tail.pre 跳过 node
        node->pre->next = tail;        // node.pre.next 指向 tail
        size--;
        return node;
    }
};

/**
 * Your LRUCache object will be instantiated and called as such:
 * LRUCache* obj = new LRUCache(capacity);
 * int param_1 = obj->get(key);
 * obj->put(key,value);
 */
```

# 易错点（本次手写复盘）

## 1. get 命中也算使用，必须移动到头部

不能只返回值，还要刷新最近使用顺序：

```cpp
Dlist* node = cache[key];
moveToHead(node);
return node->value;
```

例如容量为 `2`，依次执行 `put(1,1)、put(2,2)、get(1)、put(3,3)`。读取 `1` 后它成为最近使用，应该淘汰 `2`；如果 `get` 不移动节点，就会错误淘汰 `1`。

## 2. 淘汰节点必须同步删除哈希映射

从链表摘下尾节点并释放内存，还不够。`cache` 仍然保存着它的地址，必须一并删除，否则后续 `get` 或 `put` 会访问已经释放的节点。

```cpp
if (size > capacity) {
    Dlist* rn = deleteTail();  // 原笔记代码中对应 removeTail()
    cache.erase(rn->key);
    delete rn;
}
```

先 `erase`，再 `delete`。节点释放后不能再读取 `rn->key`。

## 3. erase 使用 key，不是 value

哈希表的映射是 `cache[key] = 节点地址`，所以淘汰时必须按节点的 `key` 删除：

```cpp
cache.erase(rn->key);    // 正确：删除对应键的映射
// cache.erase(rn->value);  // 错误：把节点的值当成键
```

例如容量为 `1`，执行 `put(1,100)、put(2,200)` 后，应淘汰键为 `1` 的节点。`erase(rn->value)` 会尝试删除键 `100`，让键 `1` 的映射残留，并在释放节点后变成悬空指针。若值刚好等于其他现存键，还可能误删那个键的映射。

**记忆：访问即刷新；淘汰删映射；删除认 key；最后释放节点。**

# 关联题目

[[leetcode 206.反转链表]]：基础的单链表指针操作。反转时先保存后继，再改 next；LRU 的双向链表操作也要先保留需要访问的节点，并同步维护前后链接，可一起练习避免断链与成环。
