---
tags: [Java/课程笔记]
---

# 11 Lambda 与课程实验

[课程总览](../../00%20课程总览.md) · [Java 目录](00%20Java%20目录.md)

[直接看动手实验](#动手实验) · [试做变式](#换个条件)

**流**　把一批数据交给一连串操作的方式。可以先想成逐一取出、判断、处理，最后汇总，不必先学并行计算。

## 入门 · 一条流怎样还原成普通循环？

Lambda 是可以交给另一个方法使用的行为。`m -> m.score() >= 60` 左端接收一条记录，右端返回真假。filter 用真假决定保留哪些记录，map 把记录变成另一种结果，collect 把结果收集起来。

给三条分数 59、60、80。先 filter 保留 60、80，再 map 提取分数，最后求和得到 140。把每一步的输入类型和输出类型写下来，就能看出从哪一步开始不能再调用姓名方法。

## 动手实验

### 同一个统计任务，用循环和流各写一次

把所有及格成绩加起来。先圈出三件事，输入来自哪里，哪些元素留下，最后把它们合成什么。两个写法共享同一份输入，便于直接对照。

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = List.of(50, 60, 70);
        int loop = 0;
        for (int x : scores) {
            if (x >= 60) loop += x;
        }
        int stream = scores.stream()
            .filter(x -> x >= 60)
            .mapToInt(x -> x)
            .sum();
        System.out.println(loop + " " + stream);
    }
}
```

> [!example]- 先预测，再展开核对输出
> ```text
> 130 130
> ```

1. `stream()` 让列表里的元素依次参加处理。filter 需要一个给出真假判断的函数，箭头左侧是当前元素，右侧是要计算的条件。50 被跳过，60 和 70 保留。

2. `mapToInt` 把包装类型转换为基本整数流。虽然两边都写 x，返回值会按目标类型拆箱。整数流直接提供 sum 方法。

3. sum 是终止操作，触发整条处理过程并返回一个整数。原列表没有被修改。若要查看中间结果，可以临时在 filter 后接 toList 并打印，再从原列表重新建流。

### 换个条件

将 sum 换为 average，为什么不能把结果直接赋给 double？

> [!example]- 查看思路
> 空流的和可以约定为零，空流没有平均值。average 返回 OptionalDouble。可先检查 isPresent 再取值，或用 orElse 明确指定无数据时的显示策略。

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
