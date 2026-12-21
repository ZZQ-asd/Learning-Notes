---
tags: [Python/课程笔记]
---

# 第六阶段 02 PyTorch 与自动求导

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

用相同数据复现手算。张量保存数据，计算图记录从权重到损失的运算。运行本节需要安装 `torch`，CPU 即可。

```python
import torch

x = torch.tensor([1., 2.])
y = torch.tensor([2., 4.])
w = torch.tensor(0., requires_grad=True)
optimizer = torch.optim.SGD([w], lr=0.1)
for step in range(20):
    optimizer.zero_grad()
    loss = ((w * x - y) ** 2).mean()
    loss.backward()
    if step == 0:
        assert loss.item() == 10 and w.grad.item() == -10
    optimizer.step()

with torch.no_grad():
    print(round((3 * w).item(), 3))  # 6.0
```

## 训练循环中谁改变了什么

1. `zero_grad` 清除上次梯度。默认多次反向传播会累加梯度。
2. 前向计算生成预测和标量损失。
3. `backward` 沿运算图使用链式法则，把导数存入叶子参数的 `.grad`。
4. `step` 读取梯度，更新权重。下一轮重新做前向计算。

扩展到 `torch.nn.Linear(2, 1)` 时，输入形状为 `(批量, 2)`，输出为 `(批量, 1)`。若标签形状为 `(批量,)`，两者相减可能广播成方阵，先用 `target.reshape(-1, 1)` 对齐。推理时 `model.eval()` 切换训练相关层的行为，`torch.no_grad()` 关闭梯度记录，两者用途不同。

**练习**　第一步之后清空梯度再计算，第二步梯度是多少？

> [!success]- 核对
> $w=1$，梯度 $5(1-2)=-5$，更新后为 1.5。若保留前一轮的梯度则会累加为 $-15$。

---

[← 第六阶段 01 机器学习与梯度下降](第六阶段%2001%20机器学习与梯度下降.md) · [目录](00%20Python%20目录.md) · [第六阶段 03 API 与 Agent 基础 →](第六阶段%2003%20API%20与%20Agent%20基础.md)
