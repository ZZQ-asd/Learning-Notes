---
tags: [Python/课程笔记]
---

# 第五阶段 02 Pandas 与可视化

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

## 入门 · 一行代表一个人还是一次测验？

一行通常代表一次观察，一列记录同一属性。索引用来定位行，列名标识字段。`df["score"]` 是一列，`df[["score"]]` 是只剩一列的二维表。两者打印相似，后续维度可能不同。

把 80、缺考、0 排成一列。按有效成绩求均值时分母为 2，均值为 40。把缺考填成零后分母变 3，均值约 26.67。填补策略改变了问题，做图前要说明选择。

## 代码与执行过程

先确定一行代表什么。下例一行代表一次测验，缺考保持缺失。同一人多次测验时，按测验平均与按人平均会有不同权重。

```python
from io import StringIO
import pandas as pd
import matplotlib.pyplot as plt

csv = StringIO("name,group,score\nLin,A,80\nXu,A,90\nHe,B,缺考\nWu,B,70\n")
df = pd.read_csv(csv)
df["score"] = pd.to_numeric(df["score"], errors="coerce")
print(df.loc[df["score"].isna(), "name"].tolist())
stats = df.groupby("group")["score"].agg(["size", "count", "mean"])
assert stats.loc["A", "mean"] == 85
assert stats.loc["B", "count"] == 1
ax = stats["mean"].plot.bar(ylim=(0, 100), rot=0, ylabel="Mean score")
ax.figure.tight_layout()
plt.show()
```

`Series` 是一列带索引的数据，`DataFrame` 是二维表。`loc` 按标签或条件选取，`iloc` 按整数位置选取。`size` 统计行，`count` 统计非空值。转换失败都会变成缺失，真实数据要先保留原列核查。

## 如何解释图

A 组柱高 85，B 组柱高 70。B 组两人只有一人成绩有效，图旁应注明样本数。类别比较用柱状图，时间趋势用折线图，两项连续变量的关系用散点图。

**练习**　求全体有效测验的均值，能否直接平均两根柱子的高度？

> [!success]- 核对
> `df["score"].mean()` 得 80。两根柱子的平均值 77.5 给每组同样权重。有效人数不同，按人数加权才得到 80。

## 进阶 · 同一个学生测验次数不同，怎样让每个人权重相同？

> [!success]- 展开推理与答案
> 先按唯一学号分组算每人均分，再对这些均分取平均。例如甲得 60、100，乙得 100，按人平均为 90，按记录平均约 86.67。全缺考学生如何处理需另行约定。

相关章节　[90 Python 综合实验](90%20Python%20综合实验.md)

---

[← 第五阶段 01 NumPy 与向量运算](第五阶段%2001%20NumPy%20与向量运算.md) · [目录](00%20Python%20目录.md) · [第六阶段 01 机器学习与梯度下降 →](第六阶段%2001%20机器学习与梯度下降.md)
