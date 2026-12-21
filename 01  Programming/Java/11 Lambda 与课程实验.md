---
tags: [Java/课程笔记]
---

# 11 Lambda 与课程实验

[课程总览](../../00%20课程总览.md) · [Java 目录](00%20Java%20目录.md)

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

---

[← 10 异常与文件读写](10%20异常与文件读写.md) · [目录](00%20Java%20目录.md) · [90 Java 期末自测 →](90%20Java%20期末自测.md)
