---
tags: [Java/课程笔记]
---

# 90 Java 期末自测

[课程总览](../../00%20课程总览.md) · [Java 目录](00%20Java%20目录.md)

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

---

[← 11 Lambda 与课程实验](11%20Lambda%20与课程实验.md) · [目录](00%20Java%20目录.md)
