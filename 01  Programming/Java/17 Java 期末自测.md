---
tags: [Java/课程笔记]
---

# 17 Java 期末自测

[课程总览](../../00%20课程总览.md) · [Java 目录](00%20Java%20目录.md)

[直接看动手实验](#动手实验) · [试做变式](#换个条件)

**测试用例**　一组输入和预期结果。先根据题意算出应该得到什么，再运行程序对照，才能发现逻辑错误。

## 入门 · 预测输出时，哪些选择发生在编译期？

在草稿上写三列，分别记变量声明类型、实际对象类型、当前访问的是字段还是方法。遇到重载先按照声明类型挑选签名，遇到重写再看对象。

若 `A a = new B();`，只改为 `B a = new B();`，创建的对象没变，编译器看到的变量类型却变了。用这个改动重做后面的“写出输出并解释”，可以检查自己是否混淆了两步。

## 动手实验

### 测试通过一次，怎样知道方法真的找到了第一个位置

先列出会让错误实现露出破绽的输入。下面检查的是有序列表的第一次命中位置。把实际值和期望值都打印出来，再尝试故意破坏程序。

```java
public class Main {
    public static void main(String[] args) {
        check(new int[]{}, 4, -1);
        check(new int[]{4, 4}, 4, 0);
        check(new int[]{1, 4}, 4, 1);
        check(new int[]{1, 2}, 4, -1);
    }

    static void check(int[] a, int key, int expected) {
        int found = -1;
        for (int i = 0; i < a.length; i++) {
            if (a[i] == key) {
                found = i;
                break;
            }
        }
        System.out.println(found == expected);
    }
}
```

> [!example]- 先预测，再展开核对输出
> ```text
> true
> true
> true
> true
> ```

1. 第一组检验循环能否安全跳过。第二组刻意让相同值出现两次，能识别误返最后一次位置的实现。

2. 第三组将目标放到末尾，能发现条件误写为 `i < a.length - 1`。第四组让所有元素都不等于目标，检验失败分支。

3. 读后面的综合题时也可以用这个办法。先写一个能区分两种理解的输入，再预测输出。小样本往往比十几个互不重复的数字更有用。

### 换个条件

删掉 break 之后，哪一组最先失败？若只测没有重复的数组会怎样？

> [!example]- 查看思路
> 第二组失败，最后一次命中把 0 覆盖为 1。其他三组仍会通过。只测试无重复数据，无法区分“第一次命中”和“最后一次命中”。

## 一 · 写出输出并解释

```java
public class Main {
    static class A {
        int x = 1;
        int value() { return x; }
    }
    static class B extends A {
        int x = 2;
        @Override int value() { return x; }
    }
    static void show(A a) { System.out.print("A "); }
    static void show(B b) { System.out.print("B "); }
    public static void main(String[] args) {
        A a = new B();
        show(a);
        System.out.println(a.x + " " + a.value());
    }
}
```

> [!success]- 解答
> 输出 `A 1 2`。重载看编译期参数类型 A，字段访问看引用声明类型 A，重写的实例方法调用看实际对象 B。B 的方法体读取自己声明的字段。

## 二 · 手写一个查找方法

要求返回目标第一次出现的下标，找不到返回 -1。不能先排序。完成后以空数组、重复值和目标缺失测试。

```java
public class Main {
    static int find(int[] a, int key) {
        for (int i = 0; i < a.length; i++) {
            if (a[i] == key) return i;
        }
        return -1;
    }
    public static void main(String[] args) {
        if (find(new int[]{}, 1) != -1 ||
            find(new int[]{7, 2, 2}, 2) != 1 ||
            find(new int[]{7}, 2) != -1) throw new AssertionError();
    }
}
```

> [!tip]- 为什么不能把 return -1 放进循环内的 else
> 第一个值不等于目标，只能排除下标 0。只有所有候选都被排除后才能宣布失败。最坏比较 n 次，额外空间为常数。

## 三 · 设计题

为选课系统设计课程、学生、选课记录。要求同一学号不能重复选同一课程，课程容量不能为负，退课能释放名额。列出数据结构和测试。

> [!success]- 参考设计
> 学生和课程各有不可变编号。课程内部用 `Set<String>` 保存已选学号，用集合大小推导剩余名额。构造时拒绝负容量，选课时检查是否已选和容量，再根据 add 结果返回状态。退课用 remove 的布尔结果。测试零容量、同学号重复选、满员、退课两次和退课后补选。若多个线程同时选课，检查与写入要作为一个整体同步。

## 进阶 · 修改声明后，下面第一题会输出什么？

> [!success]- 展开推理与答案
> 得到 `B 2 2`。重载选中 show(B)，字段通过 B 读取，实例方法仍调用 B 的实现。再考虑把变量改回 A，分别指出哪两个位置会变。

相关章节　[13 继承接口与多态](13%20继承接口与多态.md)

---

[← 16 Lambda 与课程实验](16%20Lambda%20与课程实验.md) · [目录](00%20Java%20目录.md)
