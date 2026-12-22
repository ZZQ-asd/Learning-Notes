---
tags: [Python/课程笔记]
---

# 第五阶段 02 Pandas 与可视化

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

[直接看动手实验](#动手实验) · [试做变式](#换个条件)

**索引标签**　表中每一行的名字。它可能碰巧等于行的位置，也可能是日期、学号或筛选前留下的编号。

## 入门 · 一行代表一个人还是一次测验？

一行通常代表一次观察，一列记录同一属性。索引用来定位行，列名标识字段。`df["score"]` 是一列，`df[["score"]]` 是只剩一列的二维表。两者打印相似，后续维度可能不同。

把 80、缺考、0 排成一列。按有效成绩求均值时分母为 2，均值为 40。把缺考填成零后分母变 3，均值约 26.67。填补策略改变了问题，做图前要说明选择。

## 动手实验

### 为什么筛选后的第一行编号不一定是 0

用一个只有三行的小表检查索引。筛选会去掉不符合条件的行，留下的行仍可保留原标签。分清按标签取和按位置取，能少遇到许多 KeyError。

```python
import pandas as pd
df = pd.DataFrame({"name": ["An", "Bo", "Ci"], "score": [50, 70, 90]})
mask = df["score"] >= 60
passed = df.loc[mask, ["name", "score"]]
print(mask.tolist())
print(passed.index.tolist())
print(passed.iloc[0]["name"])
print(passed.loc[1, "name"])
```

> [!example]- 先预测，再展开核对输出
> ```text
> [False, True, True]
> [1, 2]
> Bo
> Bo
> ```

1. 比较一整列会返回一列布尔值，每项对应一行。把它作为行条件，False 对应的 An 就被排除。方括号内逗号后面写要保留的列名。

2. 筛选前 Bo 在第二行，标签为 1。筛选后它排在第一行，位置为 0，标签仍为 1。iloc 看位置，loc 看标签，两条不同语句因此得到相同姓名。

3. 如果后续确实需要连续行号，可用 `passed.reset_index(drop=True)` 得到新表。若原索引代表学号或日期，重置前先确认不需要保留它。

### 换个条件

此时 passed.loc[0] 和 passed.iloc[1] 各会怎样？

> [!example]- 查看思路
> 没有标签 0，所以前者抛出 KeyError。后者按位置取第二行，返回 Ci 的记录。先观察 index 和 shape，能判断是标签缺失还是位置越界。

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
