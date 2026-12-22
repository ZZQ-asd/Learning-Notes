---
tags: [Java/课程笔记]
---

# 11 Lambda 与课程实验

[课程总览](../../00%20课程总览.md) · [Java 目录](00%20Java%20目录.md)

## 入门 · 一条流怎样还原成普通循环？

Lambda 是可以交给另一个方法使用的行为。`m -> m.score() >= 60` 左端接收一条记录，右端返回真假。filter 用真假决定保留哪些记录，map 把记录变成另一种结果，collect 把结果收集起来。

给三条分数 59、60、80。先 filter 保留 60、80，再 map 提取分数，最后求和得到 140。把每一步的输入类型和输出类型写下来，就能看出从哪一步开始不能再调用姓名方法。

## 代码与执行过程

**实验要求**　给定多次测验记录，按姓名保留最高分，忽略非法分数，筛出及格者。按成绩降序、同分姓名升序输出。先用循环写，再对照下面的流式处理。

```java
import java.util.*;
import java.util.stream.Collectors;
public class Main {
    record Mark(String name, int score) {}
    public static void main(String[] args) {
        var rows = List.of(new Mark("Lin", 50), new Mark("Lin", 80),
                           new Mark("Xu", 101), new Mark("He", 80),
                           new Mark("Wu", 59), new Mark("Bo", 90));
        Map<String,Integer> best = rows.stream()
            .filter(m -> m.score() >= 0 && m.score() <= 100)
            .collect(Collectors.toMap(Mark::name, Mark::score, Math::max));
        best.entrySet().stream()
            .filter(e -> e.getValue() >= 60)
            .sorted(Map.Entry.<String,Integer>comparingByValue().reversed()
                    .thenComparing(Map.Entry.comparingByKey()))
            .forEachOrdered(System.out::println);
    }
}
```

## 拆开阅读

record 为记录生成构造器、访问器和按组件比较的方法。Lambda `m -> ...` 接收一条记录，返回是否保留。方法引用 `Mark::name` 在这里相当于 `m -> m.name()`。遇到同名键，合并函数 `Math::max` 决定保留值。真实系统应改用唯一学号。

流的中间操作按需执行，终止操作触发计算，消费过的流不能再用。`collect` 生成新映射，随后从映射创建另一条流。

**验收**　应依次输出 Bo=90、He=80、Lin=80。把 59 改为 60，检查 Wu 加入末尾。清空输入后应无输出。

> [!success]- 循环版思路
> 先遍历记录，跳过越界行，用 `best.merge(m.name(), m.score(), Math::max)` 合并。将及格条目放入 ArrayList，再按相同比较器排序。比较两版在重复键、并列、空输入上的结果。

## 进阶 · 如果要统计每个人的平均成绩，为什么不能先过滤不及格记录？

> [!success]- 展开推理与答案
> 同一人 40 分和 80 分的平均值是 60，先删掉 40 就会变成 80。先按人分组计算平均，再决定是否显示该学生。操作顺序体现业务含义。

相关章节　[09 泛型集合与排序](09%20泛型集合与排序.md)

---

[← 10 异常与文件读写](10%20异常与文件读写.md) · [目录](00%20Java%20目录.md) · [90 Java 期末自测 →](90%20Java%20期末自测.md)
