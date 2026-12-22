---
tags: [Python/课程笔记]
---

# 90 Python 综合实验

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

## 入门 · 两条同学号的记录应该算几个人？

报告中的一行代表一次提交，一名学生却可能提交多次。读入时需要保留原始行号，汇总时需要按学号合并，输出时才需要排序。这三种顺序承担不同任务。

先只输入 `01 40` 和 `01 80`。第一次字典是 `{"01": 40}`，第二次更新为 `{"01": 80}`。此时均分是 80。若得到 60，程序算的是两次考试的平均，和题目要求的每人最高分不同。

## 从原始记录生成成绩报告

输入为多行“学号 分数”。要求忽略空行，记录格式错误的行号，同一学号取最高有效分，按分数降序、同分学号升序输出。学号前导零必须保留。先写出预期，再读实现。

```python
def report(lines):
    best, errors = {}, []
    for i, line in enumerate(lines, 1):
        if not line.strip():
            continue
        try:
            sid, raw = line.split()
            score = int(raw)
            if not 0 <= score <= 100:
                raise ValueError
        except ValueError:
            errors.append(i)
            continue
        best[sid] = max(score, best.get(sid, score))
    ranking = sorted(best.items(), key=lambda item: (-item[1], item[0]))
    avg = sum(best.values()) / len(best) if best else None
    return ranking, avg, errors

data = ["02 90", "01 80", "01 90", "03 缺考", "", "04 0", "05 101"]
ranking, avg, errors = report(data)
assert ranking == [("01", 90), ("02", 90), ("04", 0)]
assert avg == 60 and errors == [4, 7]
assert report([]) == ([], None, [])
assert report(["01 80", "01 50"])[0] == [("01", 80)]
```

## 分阶段改写

- [ ] 第一阶段先手算字典每一次变化，解释为何平均分分母为 3。
- [ ] 第二阶段将解析一行提取为函数，测试多字段、空字段和小数。
- [ ] 第三阶段把已有记录封装成班级对象，重复查询不得改动原始数据。
- [ ] 第四阶段用 `with open(..., encoding="utf-8") as f:` 打开文件，直接调用 `report(f)`。
- [ ] 第五阶段用 Pandas 的 groupby 和 max 复现最高分，并检查缺失值。
- [ ] 第六阶段给查询工具加上输入校验，区分“未找到”和零分。只有学号和最终成绩时，不应拿学号当特征训练成绩预测模型。

> [!success]- 复杂度与检查
> 共 n 行、k 个不同有效学号，忽略字段长度，平均建表时间 $O(n)$，排序 $O(k\log k)$。如果要求同分按首次录入顺序，利用字典的插入顺序和稳定排序，只按分数降序即可。

## 进阶 · 若同分时要求按首次取得最高分的先后排列，直接用字典插入顺序可以吗？

> [!success]- 展开推理与答案
> 不可以。甲先得 50，乙得 90，甲再得 90，排在前面的应是乙。保存最高分时一并记录该分数第一次出现的行号，只有严格提高时才更新行号。排序键为负分数、行号。

相关章节　[第五阶段 02 Pandas 与可视化](第五阶段%2002%20Pandas%20与可视化.md)

---

[← 第六阶段 03 API 与 Agent 基础](第六阶段%2003%20API%20与%20Agent%20基础.md) · [目录](00%20Python%20目录.md)
