---
title: "RCU (Read Copy Update: 读，复制，更新) 学习"
date: 2026-06-25 18:18:07 +0800
categories: ["OS", "OS-Misc"]
math: true
published: false
---

这篇文章主要来自以下三个系列：

- [What is RCU, Fundamentally? Part 1](https://lwn.net/Articles/262464/)
- [What is RCU? Part 2](https://lwn.net/Articles/263130/)
- [What is RCU? Part 3](https://lwn.net/Articles/264090/)

非常感谢这些高质量的文章。这篇blog充当读书笔记的作用。当然也会加入笔者自己的一些见解。

当然，本文也采用了**GLM-5.2**作为**人工智能辅助**。如果有错误的地方，可以留言告诉笔者，谢谢。

本文参考的内核代码版本: v7.0

[ToC]

## 什么是RCU？引入

- RCU, Read-Copy-Update 在2002年10月引入了Linux内核。
- 与传统的互斥锁/读写锁不同：
  - 互斥锁仅允许**一个线程**在互斥区内执行。
  - 读写锁仅允许互斥区内**多个线程读**或者**单个线程写**。读写不能同时存在。
  - RCU允许在**多个读与单个写**的并发执行。
- RCU通过维护**一个对象的不同版本**来保证读操作的连贯性。
- 这样，RCU将会在读操作上非常快。在无抢占kenel的情况下，读操作是**0开销**的。

> 这是不是很像数据库中的MVCC呢？:）
> Q1: SeqLock 难道不也可以保证读写是并发执行的吗？
> A1: Yes and No. 这是因为在写进行的过程中，seqlock会使得读进程出现重试(retry)。这就意味着所有的读操作在seqlock下与写操作同时进行时，他们**并不能完成什么工作**。而RCU能够很好地解决问题——RCU不需要让读操作重试。

## RCU 的组成部分

RCU主要有以下三个主要部分组成：

- 发布-订阅机制（用于插入）
- 等待前序已经存在的RCU读者完成（用于删除）
- 维护最新更新的对象的多种版本（用于多读者）

相关的代码请参见[/include/linux/rcupdate.h](https://elixir.bootlin.com/linux/v7.0/source/include/linux/rcupdate.h)

### 第一部分：发布-订阅机制

- RCU的一个关键属性时**安全扫描数据**的能力，即使数据**并发地被修改**。这是通过**发布-订阅**机制完成的。

我们来看如下的一些案例：首先是一个对“写操作的按序处理”案例：

```c
struct foo {
    int a;
    int b;
    int c;
};

/* ... */

p = kmalloc(sizeof(*p), GFP_KERNEL);
p->a = 1;
p->b = 2;
p->c = 3;
gp = p;
```

很遗憾，最后的四行可能会因为编译器与CPU的优化和执行导致出现**乱序执行**的情况。这样，当 `gp=p` 发生在初始化与赋值前时——我们将读取到未初始化的值。

我们可以通过内存序来保证他们的执行，也就是通过 `smp_store_release` 与 `write_once` 的方式来执行。release语义可以保证**发生在当前操作的读写操作不会重排到当前的写操作之后**。但是内存屏障“臭名昭著” (notoriously) 地复杂。（原文是这么说的，不要骂我QAQ）。因此，我们可以直接使用`rcu_assign_pointer`来执行这样的操作。

```c
p = kmalloc(sizeof(*p), GFP_KERNEL);
p->a = 1;
p->b = 2;
p->c = 3;
rcu_assign_pointer(gp, p);      // Instead of gp = p;
```

`rcu_assign_pointer` 将会*发布*一个新的结构，强制编译器和CPU在执行“将p赋值到gp”前，首先执行完对“p的成员的赋值”。我们也来看看具体的操作：

```c
#define rcu_assign_pointer(p, v)                          \
context_unsafe(                                  \
    uintptr_t _r_a_p__v = (uintptr_t)(v);                      \
    rcu_check_sparse(p, __rcu);                          \
                                          \
    if (__builtin_constant_p(v) && (_r_a_p__v) == (uintptr_t)NULL)          \
        WRITE_ONCE((p), (typeof(p))(_r_a_p__v));              \
    else                                      \
        smp_store_release(&p, RCU_INITIALIZER((typeof(p))_r_a_p__v)); \
)
```

很明显这里面采用的是 `write_once + smp_store_release` 的方式来保证：编译器不会随意优化这一次的store，保证store的完整性和写入内存；同时保证在这之前对 `p` 的内存操作不会重排到本次操作之后。

但是仅对“写操作按序处理”是不足的。我们来看一个“对读操作按序处理”的案例：

```c
p = gp;
if (p != NULL) {
    do_something(p->a, p->b, p->c);
}
```

一些激进的优化可能会先预取`p->a`，`p->b`，`p->c`的值，再取`p`的值用于测试`p`是否为`NULL`! 这可能会在一些优化中出现：我先猜测 `p` 的值，获取它成员的值，然后再获取 `p` 的值，验证 `p` 的猜测是否正确。

因此，我们需要做的事情是：保证 **`p = gp`的读操作与判断非空操作不能被重排到`do_something`的读操作之后** 。这样我们就至少需要一个 `smp_load_acquire` 操作来保证 **后面的读写/内存操作不会重排到当前的读操作之前**。

RCU将会采用的操作如下所示：

```c
rcu_read_lock();
p = rcu_dereference(gp);
if (p != NULL) {
    do_something_with(p->a, p->b, p->c);
}
rcu_read_unlock();
```

`rcu_dereference` -> 可以看作**订阅**了一个特定指针的给定值。保证了在dereference操作后的所有操作将会**看到在所有发布操作 `rcu_assign_pointer` 前的任何初始化操作**。

`rcu_derefernce`中，通过`rcu_derefernce_check`来检查是否获取了对应的锁（例如 `rcu_read_lock()`）。并且需要采用 `READ_ONCE`来保证仅对对象读取一次，保证其读取完整性。同时告诉程序员：这是一个受到rcu保护的结构。在非抢占情况下，他们几乎不会有任何代码开销。

`rcu_read_lock()` 与 `rcu_read_unlock()` 操作是相互搭配且必须的：他们定义了RCU 读侧的区域。但是和普通的锁不同：他们并不自旋，也不阻塞，不会阻挡读操作的并发执行。在非抢占操作系统中甚至不生成任何代码。在抢占操作系统中，需要设置memory_barrier防止中断后该线程被调度走导致破坏 `rcu_read` 区域的性质。后面我们再进一步了解。

更进一步，`rcu_dereference()` 和 `rcu_assign_pointer()` 是非常底层的源语，我们可以用于构建受到RCU保护的数据结构，但是实际上我们更倾向于使用**更高层级**的接口。在Linux中，我们已经在list中使用。在linux中，我们有两种经典的链表：list和hlist。他们都是**双循环链表**，前者与后者的区别是**后者存在一个不承载任何数据的头节点**。list与hlist分别如下图所示，我们可以阅读[/include/linux/rculist.h](https://elixir.bootlin.com/linux/v7.0/source/include/linux/rculist.h)的相关代码。

首先我们来看list的例子～

![img](/assets/img/posts/os-misc/3143301-20260617160538687-1067462766.png)


我们来看几个例子：

```c
struct foo {
  struct list_head list;
  int a;
  int b;
  int c;
};
LIST_HEAD(head);

/* . . . */

p = kmalloc(sizeof(*p), GFP_KERNEL);
p->a = 1;
p->b = 2;
p->c = 3;
list_add_rcu(&p->list, &head);
```

在这里，`list_add_rcu` 将会在更新链表的时候对读者可见。也就是这一步将会对更新者互斥，但是读取者不会被阻塞。我们来简单看看这一部分：

```c
static inline void list_add_rcu(struct list_head *new, struct list_head *head)
{
    __list_add_rcu(new, head, head->next);
}
static inline void __list_add_rcu(struct list_head *new,
        struct list_head *prev, struct list_head *next)
{
    if (!__list_add_valid(new, prev, next))
        return;

    new->next = next;
    new->prev = prev;
    rcu_assign_pointer(list_next_rcu(prev), new);
    next->prev = new;
}
#define list_next_rcu(list) (*((struct list_head __rcu **)(&(list)->next)))
```

在这里，我们将要把`p`作为新的节点加入到`head`对应的链表中。`__rcu` 是一个用于Sparse作静态检查的宏，我们不过多赘述细节。

我们可以看到，在`list_add_rcu`中，我们采用了`rcu_assign_pointer`来**发布**我们的rcu结构体。我们已经了解了这是通过 `WRITE_ONCE` 和 `smp_store_release` 来实现的。

同样，订阅这样的一个RCU保护的链表也非常简单直接。

```c
rcu_read_lock();
list_for_each_entry_rcu(p, head, list) {
    do_something_with(p->a, p->b, p->c);
}
rcu_read_unlock();
#define list_for_each_rcu(pos, head)          \
    for (pos = rcu_dereference((head)->next); \
         !list_is_head(pos, (head)); \
         pos = rcu_dereference(pos->next))
```

同样，我们通过：(1) `rcu_read_lock()` 和 `rcu_read_unlock()` 来明确我们的rcu关键区域。然后再通过 `rcu_dereference` 来读取对应的指针。这就是**订阅**过程。

> Q2: 如果 `list_for_each_entry_rcu()` 与 `list_add_rcu()` 同时发生，它怎么防止segfault呢？
> A2: 什么情况下会发生segfault呢？加载到不完整的数据——也就是load和store操作不是原子的。但是在linux中，我们通过`READ_ONCE`和`WRITE_ONCE`中的volatile，告诉编译器：不要拆散我们的load和store操作。因此要么我们将不会读取到下一个链表节点（我们还没有add），要么我们读到了已经增加好的节点。因此不会出现segmentation fault。

接下来我们来看hlist的例子：

![img](/assets/img/posts/os-misc/3143301-20260617160602848-1604870479.png)

相似地我们有：

```c
struct foo {
  struct hlist_node *list;
  int a;
  int b;
  int c;
};
HLIST_HEAD(head);

/* . . . */

p = kmalloc(sizeof(*p), GFP_KERNEL);
p->a = 1;
p->b = 2;
p->c = 3;
hlist_add_head_rcu(&p->list, &head);
rcu_read_lock();
hlist_for_each_entry_rcu(p, head, list) {   // 旧版的kernel需要增加一个q作为tpos用于还原结构体。现在我们不再需要了。
    do_something_with(p->a, p->b, p->c);
}
rcu_read_unlock();
static inline void hlist_add_head_rcu(struct hlist_node *n,
                    struct hlist_head *h)
{
    struct hlist_node *first = h->first;

    n->next = first;
    WRITE_ONCE(n->pprev, &h->first);
    rcu_assign_pointer(hlist_first_rcu(h), n);
    if (first)
        WRITE_ONCE(first->pprev, &n->next);
}
#define hlist_for_each_entry_rcu(pos, head, member, cond...)        \
    for (__list_check_rcu(dummy, ## cond, 0),            \
         pos = hlist_entry_safe(rcu_dereference_raw(hlist_first_rcu(head)),\
            typeof(*(pos)), member);            \
        pos;                            \
        pos = hlist_entry_safe(rcu_dereference_raw(hlist_next_rcu(\
            &(pos)->member)), typeof(*(pos)), member))
```

> Q3: 我们为什么需要传递两个指针值给`hlist_for_each_entry_rcu`呢？
> Disclaim: 这个问题在v7.0已经不存在了，因为我们无需再从成员中还原结构体，并且检查结构体是否为NULL。

我们来分析一下现在的代码：

- `__list_check_rcu` 检查当前是否在临界区内，非调试情况下几乎没有开销。
- `hlist_first_rcu` 获取 hlist 的 first 头节点。通过 `rcu_dereference_raw` 实现安全的rcu读取。并通过 `hlist_entry_safe` 来还原得到对应的结构体。
- 判断当前节点是否为空。
- 获取下一个对应的节点。同样我们需要保证rcu读取安全。

我们可以总结一个相关的表格如下：

![img](/assets/img/posts/os-misc/3143301-20260618161127072-317805322.png)

接下来我们跟着文章来了解：如何安全地**释放、替换、移除**节点。

### 第二部分：“等待前序的RCU读者完成”机制

- RCU可以等待前序的操作完成，而无需**跟踪前序的每一个操作**，不需要担心**表现降级，拓展性问题，复杂的死锁情况**，以及**显式跟踪每一个操作下，内存泄露问题**，这是相对于其他采取**引用计数，读写锁，事件，信号**等方式具有的优势。
- 在RCU中，我们认为事务将等待在**RCU读侧关键区**中(RCU read-side critical section)。前面介绍过，一对 `rcu_read_lock()` 与 `rcu_read_unlock()` 就形成了一个关键区域。
- RCU关键区域可以嵌套，但是其中的代码不应该显式阻塞或者睡眠（SRCU可以）。我们后面再学习这是如何实现的。

我们可以看到如下的图所示：

![img](/assets/img/posts/os-misc/3143301-20260618173143639-1106591880.png)

- Remove: 写者将旧数据从数据结构中清除。更新指针。此时旧的数据仍然在内存中，这也是“多个版本”的原因。
- Critical section: 蓝色区域就是我们配对 `rcu_read_lock()` 与 `rcu_read_unlock()` 形成的 rcu关键区域。他们不断地进出黄色的宽限区域。
- Grace period: 黄色区域是我们的宽限区域。在这里，更新者将等待读者退出。
- Reclamation 回收数据。释放旧数据的内存。

但是我们需要清除地认识到，**RCU读侧的关键区域**，如果在**宽限区域开始后**才进入其关键区域，那么它们将会读到**新的数据**，因此其关键区域**可以扩展到宽限区域之外**。

接下来我们继续看一个例子。这个例子展示了采用RCU等待读者的情况：

- 做出修改：替换链表的一个元素。
- 宽限区域等待：等待所有先于宽限区域执行的，已经存在的读者完全结束。(例如，采用 `synchronize_rcu()` 源语)。我们之前也提到了，这是为了防止读者读到被移除的数据。
- 清除旧的数据。释放空间。

这样我们就有两份代码：

<table>
<tr>

<td>

```c
// reader's code.
struct foo {
  struct list_head list;
  int a;
  int b;
  int c;
};
LIST_HEAD(head);

/* . . . */

rcu_read_lock();
list_for_each_entry_rcu(p, head, list) {
    printf("p.a: %d ", p->a);
    printf("p.b: %d ", p->b);
    printf("p.c: %d ", p->c);
}
rcu_read_unlock();
```

</td>

<td>

```c
// Writer's code.
struct foo {
  struct list_head list;
  int a;
  int b;
  int c;
};
LIST_HEAD(head);

/* . . . */

p = search(head, key);
if (p == NULL) {
/* Take appropriate action, unlock, and return. */
}
q = kmalloc(sizeof(*p), GFP_KERNEL);
*q = *p;        // copy; 此处复制。
q->b = 2;
q->c = 3;
// 做出修改：
list_replace_rcu(&p->list, &q->list);
// 宽限区域等待读者完成；
synchronize_rcu();
// 删除旧数据。
kfree(p);
```

</td>

</tr>
</table>

`synchronize_rcu()` 是如何在非抢占kernel的情况下实现的呢？

- 在非抢占kernel的情况下，`rcu_read_lock()` 和 `rcu_read_unlock()` 是几乎不产生任何代码的。在关键区域内，**其中的代码不应该显式阻塞或者睡眠**。因此除非离开关键区域，否则CPU无法实现上下文切换。在抢占kernel的情况下，关键区域将执行 `preempt_disable()` 来防止中断出现上下文切换。
- 这样，`synchronize_rcu()` 就只需要在**所有CPU**都经历了**一次上下文切换**后了解到所有的先于 `synchronize_rcu()` 调用的读者关键区域都已经完成，这样就可以安心返回了。
- 最简单的实现方法就是轮询每个CPU强制让他们发生上下文切换。只要所有的CPU都发生了一次上下文切换，就说明可以返回。
- 但是在实时抢占系统上，这样的方式是无法实现的。因此实时rcu使用了另一种方法。我们这里暂时不讨论。

现有的 `synchronize_rcu()` 将所有的：

- 硬件中断禁止与启用区域
- 抢占禁用与启用区域
- 硬件中断程序本身与软中断程序本身
- NMI处理程序

都视为 rcu 的关键区域。因为这些区域都不会发生上下文切换。

在了解了 `synchronize_rcu()` 的简单版同步机制后，我们接下来需要进一步了解：rcu读者是如何遍历一个并发更新的链表的。

### 第三部分：维护最新更新的对象的多种版本

我们通过如下的两个例子来了解rcu是如何来维护多个版本的。例子一展示了删除一个链表元素。例子二展示了元素的替换。

#### 例子一：对元素的删除

```c
struct foo {
  struct list_head list;
  int a;
  int b;
  int c;
};
LIST_HEAD(head);

/* . . . */

p = search(head, key);
if (p != NULL) {
    list_del_rcu(&p->list);
    synchronize_rcu();
    kfree(p);
}
```

存在多个读者的情况下，我们仔细分析这段代码做了什么。

- 首先回顾读者：
  - 读者通过 `list_for_each_entry_rcu` 来遍历整个链表，通过 `rcu_dereference` 来获取当前指针指向的地址，并还原对应的结构体。
  - `rcu_dereference` 中，通过 `rcu_read_lock` 与 `rcu_read_unlock` 表明读者已经进入rcu关键区域。此时，CPU将无法发生上下文切换，直到离开关键区域。
  - 进行读取操作后，通过 `rcu_dereference` 获取当前结构体中next指向的下一个地址。
- 对于写者：
  - 写者将不会关注读者。写者将直接更新，“删除”掉对应的节点（这里的删除并不是真正的删除，而是将待删除节点的上一个节点的`next`字段与待删除节点的下一个节点的`prev`字段进行修改）。
  - 随后进入 `synchronize_rcu()` 等待读者完成读。
  - 所有先于`synchronize_rcu()`调用的读者都离开关键区域后，`synchronize_rcu()`结束调用并且返回。

因此我们的读者会有两种状态：

- 先于 `synchronize_rcu()` 进入到临界区。这时候，读者所遍历的列表中存在的是没有被删除 p 节点，但是待删除节点的 `next` 已经被修改。如下图所示：

![img](/assets/img/posts/os-misc/3143301-20260619215821815-674453416.png)

- 在所有的第一种状态的读者已经执行结束之后，进入回收阶段。在回收没有完成之前，也就是一部分后于 `synchronize_rcu()` 进入到临界区的读者将不会感知到 p 节点，即使 p 节点仍然在它们的缓存中。

![img](/assets/img/posts/os-misc/3143301-20260623165838260-1772779256.png)

- 最后回收阶段结束，我们的 p 节点也将进行释放。

![img](/assets/img/posts/os-misc/3143301-20260623170351859-1950039168.png)

#### 例子二：对元素的替换

```c
q = kmalloc(sizeof(*p), GFP_KERNEL);
*q = *p;
q->b = 2;
q->c = 3;
list_replace_rcu(&p->list, &q->list);
synchronize_rcu();
kfree(p);
```

过程与原理如下动图所示。

![img](/assets/img/posts/os-misc/3143301-20260623173707127-1236434658.gif)

> Q4: 如何修改删除示例以允许两个以上的列表版本处于活动状态？
> A4:

```c
lock(&mutex);
p = search(head, key);
if (p != NULL) {
    list_del_rcu(&p->list);
    unlock(&mutex);
    synchronize_rcu();
    kfree(p);
} else {
    unlock(&mutex)
}
```

> Q5: 在任何给定时间，给定列表的 RCU 版本可以有多少个处于活动状态?

A5: 取决于同步机制的设置。如果在更新时采用的单个信号量保护横跨整个宽限期，则最多只有两个版本：旧版本和新版本。因为在宽限期中拿锁，则只有一个写者可以进入。这样就只有更新后的版本和没有更新的版本。

如果只有读取，更新部分被锁保护，那么我们就有可能有多个版本的情况出现。这是因为多个写者可以“并发”地修改数据结构并进入各自的“宽限期”中。这样就会出现多个版本。

### 第四部分：实验

实践是检验真理的最好标准。我们需要在linux上实验一下。众所周知，我的代码水平不太行。所以实践和学习才能提升水平。

#### 一：构建系统，工具链选择与第三方库加入

我们采用CMake 4.22.1 + clang 22.1.7来为我们的学习作为打底。第三方库则采用的是最为常用的 [urcu](https://github.com/urcu/userspace-rcu) 来实现。

> 为什么不直接使用 `linux/rcupdate.h` 呢？
> 使用 `linux/rcupdate.h` 要求我们需要编写 `.ko` 的内核模块文件。同样内核模块文件很容易导致内核崩溃，因此我们尽可能避免编写内核模块代码。
