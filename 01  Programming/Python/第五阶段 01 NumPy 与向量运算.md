---
tags: [Python/课程笔记]
---

# 第五阶段 01 NumPy 与向量运算

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

把每一行看成一个样本，每一列看成一个特征。算之前先写形状，再确定沿哪个轴汇总。

```python
import numpy as np

X = np.array([[1, 60], [2, 80], [3, 100]], dtype=float)
mu = X.mean(axis=0)
sigma = X.std(axis=0)
Z = (X - mu) / np.where(sigma == 0, 1, sigma)
print(X.shape, mu, X.mean(axis=1))
assert np.allclose(Z.mean(axis=0), 0)
w = np.array([2, 0.5])
assert np.allclose(X @ w, [32, 44, 56])
```

## 形状推演

- `X` 的形状为 `(3, 2)`。`axis=0` 消去行轴，得到两列均值 `[2, 80]`。`axis=1` 每行得到一个数。
- `X - mu` 按末尾维度对齐，同一组均值应用到每一行。广播要求相应维度相等或有一个为 1。
- `X * w` 按元素相乘，保留两列。`X @ w` 每行做内积，结果为 `(3,)`。第一行是 $1\times2+60\times0.5=32$。
- `X[:, 0]` 是一维，`X[:, :1]` 保留列维度。基本切片通常共享数据，独立修改先 `.copy()`。

**练习**　取分数至少 80 的行，只输出第一列。怎样让每一行减去自己的均值？

> [!success]- 核对
> `X[X[:, 1] >= 80, 0]` 得到 2、3。行中心化用 `X - X.mean(axis=1, keepdims=True)`，此时均值形状为 `(3, 1)`。

---

[← 第四阶段 02 迭代器与装饰器](第四阶段%2002%20迭代器与装饰器.md) · [目录](00%20Python%20目录.md) · [第五阶段 02 Pandas 与可视化 →](第五阶段%2002%20Pandas%20与可视化.md)
