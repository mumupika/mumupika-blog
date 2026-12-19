---
title: "Chap 4: 中级SQL"
date: 2025-03-07 14:24:13 +0800
categories: ["DataBase"]
math: true
published: true
media_subpath: /assets/img/posts/database
---

参考书目：《数据库系统概念》第7版，机械工程出版社
Reference: *Database System Concepts, 7th Edition*


## 4.1 连接表达式

- **自然连接(natural join)** 运算作用于两个关系，并产生一个关系作为结果。
- 进行如下考虑：
  - 两个关系中**都出现的属性**。
  - 这些**属性的值相等**的元组。
- 将符合上述条件的元组选择出来，并进行连接。**相同属性**的部分将不会重复，**不同属性**的部分将都体现在元组之中。
- 这样我们有以下的两个等价写法：

```sql
select name,course_id
from student,takes
where student.ID = takes.ID
```

```sql
select name,course_id
from student natural join takes
```

- 也可以自然连接**多个属性**。
