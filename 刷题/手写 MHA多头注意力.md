---
tags:
  - 深度学习
  - Attention
  - PyTorch
  - 手撕
date: 2026-12-08
练习次数: 1
---
# 题目

使用 Python / PyTorch 手写多头自注意力（Multi-Head Self-Attention），不能直接调用封装好的 Attention 来完成主体计算。

约定输入 `x` 为 `[B,T,D]`：批大小、序列长度、特征维度；头数为 `H`，要求 `D % H == 0`，每头维度 `d=D/H`。输出仍是 `[B,T,D]`。

支持因果遮罩和 Padding 遮罩；返回输出及每个头的注意力权重。本次练习不含位置编码、残差、LayerNorm、KV Cache 与交叉注意力，它们可以作为后续扩展。

选题依据：[[小红书手撕题频率排序_2026-10-30]] 中，MHA（含 Mask 变体）被 3 篇样本提及，在模型与工程实现类中最多。样本没有完整统一题干，这里明确采用上述练习版本。

# 思路：先理解一个头

每个位置都要从整句话中收集信息：

- `Q`（Query）：这个位置想找什么。
- `K`（Key）：每个位置提供什么线索，用来与 Q 匹配。
- `V`（Value）：匹配后真正取走、汇总的信息。

它们来自同一个输入，但经过三组不同的可学习线性变换，所以 **Self-Attention 不代表 Q、K、V 的数值相同**。

计算顺序是：Q 与各个 K 算分数 → 缩放 → 遮住不能看的位置 → Softmax 变成权重 → 按权重汇总 V。标准公式见 [Attention Is All You Need，第 3.2 节](https://arxiv.org/html/1706.03762v7#S3.SS2)。

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^T}{\sqrt d}+M\right)V
$$

这里 `M` 在可见位置取 0，在禁止位置取负无穷。代码用布尔遮罩实现同样的操作。

## 用两个位置算一遍

只看某一个头，设每头维度 `d=1`，已经算好的向量为：

```text
Q = [[1], [2]]
K = [[1], [0]]
V = [[10], [20]]
```

此处直接给出投影后的 Q/K/V，是为了把注意力计算单独看清楚。

| 步骤 | 第一个位置 | 第二个位置 |
| --- | --- | --- |
| 与两个 K 分别点积 | `[1,0]` | `[2,0]` |
| 除以 sqrt(d)，这里为 1 | `[1,0]` | `[2,0]` |
| 按行 Softmax | 约 `[0.7311,0.2689]` | 约 `[0.8808,0.1192]` |
| 加权汇总 V | `0.7311×10+0.2689×20≈12.689` | `0.8808×10+0.1192×20≈11.192` |

所以注意力输出是对 **V 的加权求和**；Q 和 K 用来决定权重。

如果加上因果遮罩，第一个位置不能看第二个位置，分数变为 `[1,-inf]`，Softmax 为 `[1,0]`，输出就是 `10`。第二个位置能看自己和前面，输出仍约为 `11.192`。

# 多头到底怎么拆

多头就是让不同的投影子空间分别计算注意力，再拼接结果，最后经过输出投影。一次 `D→D` 的线性变换后按列拆成 H 份，等价于 H 组 `D→d` 的投影，并非只让每个头读取原始输入的一小部分。

例如 `B=2,T=3,D=8,H=2,d=4`：

| 步骤 | 形状 | 含义 |
| --- | --- | --- |
| 输入 x | `[2,3,8]` | 两条序列，每条三个位置 |
| 分别投影 Q/K/V | 各 `[2,3,8]` | 三组独立参数 |
| reshape | `[2,3,2,4]` | 每个位置拆出两个头 |
| transpose(1,2) | `[2,2,3,4]` | 让每个头独立处理三个位置 |
| Q @ K.transpose(-2,-1) | `[2,2,3,3]` | 每个查询对三个键打分 |
| Softmax 后乘 V | `[2,2,3,4]` | 每个头收集信息 |
| 转回并拼接 | `[2,3,8]` | 同一位置的两个头接起来 |
| 输出投影 | `[2,3,8]` | 混合各头的信息 |

**不能直接把 `[B,T,D]` reshape 成 `[B,H,T,d]`。** 例如两个位置的投影结果分别为 `[a,b,c,d]` 和 `[e,f,g,h]`，拆成两头后，第一个头应拿到两个位置的 `[a,b]`、`[e,f]`，第二个头拿到 `[c,d]`、`[g,h]`。先得到 `[T,H,d]` 再交换维度才能保持这种对应关系。

# Mask：先约定 True 的意思

下面代码使用两个参数，含义各自固定：

| 参数 | 形状 | True 的含义 |
| --- | --- | --- |
| `attn_mask` | `[T,T]` | 允许这个查询看这个键 |
| `key_padding_mask` | `[B,T]` | 这个键是 Padding，应屏蔽 |

内部统一转换成 `blocked`：**True 表示禁止关注**，形状广播到 `[B,H,T,T]`。

长度为 3 的因果 `attn_mask` 是下三角：

```text
True   False  False
True   True   False
True   True   True
```

行是查询位置，列是被关注的键位置。若一条序列的 `key_padding_mask=[False,False,True]`，就屏蔽最后一列，因为任何查询都不应从该 Padding 键取信息。

Padding Mask 屏蔽的是键，不会自动把 Padding 查询位置的输出设为 0；训练时还需在损失中忽略这些查询位置。

不同接口的布尔语义可能不同：本笔记 `attn_mask` 的 True=允许，与 [PyTorch scaled_dot_product_attention](https://docs.pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html) 一致；[nn.MultiheadAttention](https://docs.pytorch.org/docs/stable/generated/torch.nn.MultiheadAttention.html) 的布尔 `attn_mask` 和 `key_padding_mask` 则用 True 表示屏蔽。

# 完整代码（PyTorch）

为便于对照，本版四个线性层均不使用 bias。Dropout 作用在注意力权重上；返回的是 Dropout 前的权重，方便检查遮罩和行和。

```python
import math
import torch
from torch import nn


class MultiHeadSelfAttention(nn.Module):
    def __init__(self, d_model, num_heads, dropout=0.0):
        super().__init__()
        if num_heads <= 0 or d_model <= 0 or d_model % num_heads != 0:
            raise ValueError("d_model 必须是 num_heads 的正整数倍")
        self.num_heads = num_heads
        self.head_dim = d_model // num_heads
        self.q_proj = nn.Linear(d_model, d_model, bias=False)
        self.k_proj = nn.Linear(d_model, d_model, bias=False)
        self.v_proj = nn.Linear(d_model, d_model, bias=False)
        self.out_proj = nn.Linear(d_model, d_model, bias=False)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x, attn_mask=None, key_padding_mask=None,
                is_causal=False):
        B, T, D = x.shape
        H, d = self.num_heads, self.head_dim

        def split_heads(y):
            return y.reshape(B, T, H, d).transpose(1, 2)

        q = split_heads(self.q_proj(x))  # [B,H,T,d]
        k = split_heads(self.k_proj(x))
        v = split_heads(self.v_proj(x))
        scores = (q @ k.transpose(-2, -1)) / math.sqrt(d)

        blocked = torch.zeros(B, 1, T, T, dtype=torch.bool,
                              device=x.device)
        if is_causal:
            future = torch.ones(T, T, dtype=torch.bool,
                                device=x.device).triu(diagonal=1)
            blocked = blocked | future[None, None, :, :]
        if attn_mask is not None:
            if attn_mask.dtype != torch.bool or attn_mask.shape != (T, T):
                raise ValueError("attn_mask 应为 [T,T] 的布尔张量")
            allowed = attn_mask.to(x.device)
            blocked = blocked | (~allowed)[None, None, :, :]
        if key_padding_mask is not None:
            if (key_padding_mask.dtype != torch.bool or
                    key_padding_mask.shape != (B, T)):
                raise ValueError("key_padding_mask 应为 [B,T] 的布尔张量")
            padding = key_padding_mask.to(x.device)
            blocked = blocked | padding[:, None, None, :]

        scores = scores.masked_fill(blocked, float("-inf"))
        # 一整行都被屏蔽时，softmax([-inf,...,-inf]) 会产生 NaN。
        # 本实现约定这类行权重全为 0：先以全 0 分数安全计算，再清零。
        fully_blocked = blocked.all(dim=-1, keepdim=True)
        scores = scores.masked_fill(fully_blocked, 0.0)
        weights = torch.softmax(scores, dim=-1)
        weights = weights.masked_fill(blocked, 0.0)

        context = self.dropout(weights) @ v  # [B,H,T,d]
        context = context.transpose(1, 2).contiguous().view(B, T, D)
        return self.out_proj(context), weights
```

全屏蔽行的零输出是本实现明确规定的边界行为。四个投影均无 bias，所以所有头都无可见键时，输出投影之后仍为零。

## 怎么验证

将下面代码放在类定义后运行。第一部分把投影参数复制给官方模块，核对普通输入、因果 Mask 和 Padding Mask；第二部分检查全屏蔽行及反向传播。

```python
torch.manual_seed(0)
model = MultiHeadSelfAttention(8, 2, dropout=0.0).double().eval()
reference = nn.MultiheadAttention(8, 2, dropout=0.0, bias=False,
                                  batch_first=True).double().eval()
with torch.no_grad():
    reference.in_proj_weight.copy_(torch.cat([
        model.q_proj.weight, model.k_proj.weight, model.v_proj.weight
    ], dim=0))
    reference.out_proj.weight.copy_(model.out_proj.weight)

x = torch.randn(2, 3, 8, dtype=torch.float64)
allowed = torch.ones(3, 3, dtype=torch.bool).tril()
padding = torch.tensor([[False, False, True], [False, False, False]])
for causal, pad in [(False, None), (True, None), (True, padding)]:
    y, w = model(x, is_causal=causal, key_padding_mask=pad)
    # 官方 nn.MultiheadAttention 的 True=禁止，需反转 allowed。
    yr, wr = reference(x, x, x, attn_mask=~allowed if causal else None,
                       key_padding_mask=pad, average_attn_weights=False)
    torch.testing.assert_close(y, yr)
    torch.testing.assert_close(w, wr)

# 显式 allowed mask 与 is_causal=True 应等价。
y1, w1 = model(x, attn_mask=allowed)
y2, w2 = model(x, is_causal=True)
torch.testing.assert_close(y1, y2)
torch.testing.assert_close(w1, w2)
assert torch.all(w1.masked_select((~allowed)[None, None, :, :]) == 0)

# 全屏蔽：检查零权重、零输出和有限梯度，不要求官方模块同样处理。
x_grad = x.clone().requires_grad_()
y, w = model(x_grad, attn_mask=torch.zeros(3, 3, dtype=torch.bool))
assert torch.all(y == 0) and torch.all(w == 0)
y.sum().backward()
assert torch.isfinite(x_grad.grad).all()
assert all(p.grad is not None and torch.isfinite(p.grad).all()
           for p in model.parameters())
print("MHA checks passed")
```

# 复杂度

计入 Q/K/V 和输出投影，时间为 `O(B*T*D² + B*T²*D)`。本版显式保存每头的注意力矩阵，前向中间张量空间为 `O(B*H*T² + B*T*D)`，不含参数。不要只报注意力点积部分的复杂度而漏掉投影。

# 易错点

1. **缩放除以 sqrt(d)，不是 sqrt(D) 或 sqrt(T)。** 点积累加的是单个头的 d 个分量。
2. **Softmax 用 dim=-1。** 同一个查询，要在所有键之间分配权重；普通非全屏蔽行的权重和为 1。
3. **Mask 放在 Softmax 前。** 将禁止位置填成负无穷，让概率为 0；填成 0 分仍会得到正权重。
4. **不要弄反因果方向。** 屏蔽右上三角，允许自己及左侧历史位置。
5. **Padding Mask 要变成 [B,1,1,T]。** 键对应最后一维，不能误屏蔽成查询行。
6. **拆头要先 reshape 再 transpose；合头要先 transpose 再 contiguous/view。** 只改形状不能代替交换维度。
7. **不能漏掉 W_O 输出投影。** 多头结果拼接后还需要混合。
8. **全屏蔽行要单独处理。** 不能对全负无穷直接 Softmax，也不要仅用大负数代替就认为解决了：这样可能得到均匀分布，重新关注被屏蔽的键。
9. **推理时关闭 Dropout。** 本版使用 nn.Dropout，调用 eval() 即可；返回的 weights 是 Dropout 前的值。

# 关联与练习顺序

- 分类入口：[[深度学习]]。
- 先把 `num_heads=1` 当作单头练习，再恢复多头形状变化，最后加入两种 Mask。
- 复习时先默写形状表，再写代码；至少能解释 `K.transpose(-2,-1)`、`sqrt(d)`、`softmax(dim=-1)` 和合头过程。
