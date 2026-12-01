---
title: G1 GC 引用处理阶段 Mark Stack 溢出问题分析
date: 2025-10-21
categories:
  - jvm
tags:
  - g1-gc
  - mark-stack
  - reference-processing
  - troubleshooting
excerpt: G1 Remark 引用处理阶段 Mark Stack 溢出的机制分析：本地队列与全局栈、容量单位、fail-fast 原因及按需扩容修复。
---

# G1 GC 引用处理阶段 Mark Stack 溢出问题分析

> 实现范围：现场日志中的版本为 OpenJDK 17.0.9+11；下文的旧实现机制对照上游 JDK17u，动态扩容机制对照 JDK-8280087 的主线修复。源码说明不等同于已经验证现场二进制或定制分支。
>
> `weak_refs_work`
>
>  是方法名称，不代表问题只涉及 Java
>
> `WeakReference`
>
> 。

## 背景

某 Java 作业在运行过程中发生 JVM Fatal Error，崩溃点位于 G1 GC 的 Remark 阶段。错误日志的核心信息如下：



```
# A fatal error has been detected by the Java Runtime Environment:
#
#  Internal Error (g1ConcurrentMark.cpp:1555)
#  fatal error: Overflow during reference processing, can not continue.
#  Please increase MarkStackSizeMax and restart.
#
# JRE version: OpenJDK Runtime Environment (17.0.9+11)
# Java VM: OpenJDK 64-Bit Server VM (17.0.9+11, mixed mode, tiered,
#          compressed oops, compressed class ptrs, g1 gc, linux-amd64)
# Problematic frame:
# V  [libjvm.so]  G1ConcurrentMark::weak_refs_work(bool)
```

从调用栈可以看到，当前线程是 `VMThread`，问题发生在：



```
G1ConcurrentMark::weak_refs_work(bool)
G1ConcurrentMark::remark()
VM_G1PauseConcurrent::doit()
VM_Operation::evaluate()
VMThread::evaluate_operation(VM_Operation*)
VMThread::run()
```

这说明 JVM 在 G1 并发标记周期的 Remark 引用处理阶段检测到 Mark Stack 溢出，并主动触发了进程终止。该栈能定位阶段，但不能单独证明是哪个引用类型、哪个业务对象图产生了任务峰值。

## 问题现象

崩溃日志中给出的提示是：



```
Overflow during reference processing, can not continue.
Please increase MarkStackSizeMax and restart.
```

直觉上，这似乎意味着只要增大 `-XX:MarkStackSizeMax` 就可以规避问题。但实际排查发现，在部分 JDK 版本中，这个提示并不完全准确：单纯调大 `MarkStackSizeMax` 并不能解决该问题。

原因在于，相关版本的 G1 实现虽然提供了全局 Mark Stack 的扩容接口，但在引用处理阶段发生 Mark Stack 不足时，并没有真正触发动态扩容逻辑。因此，即便把 `MarkStackSizeMax` 设置得很大，也可能无法改变实际使用中的 Mark Stack 容量。

## G1 Mark Stack 的作用

### 已标记不等于已扫描

假设对象图为 `GC Root → a → b → c`。标记线程发现 `b` 时，可以先把 `b` 的对象起始地址对应的位图 bit 设为 1，但这只表示 “已经发现并需要保留 b”，不表示 “已经扫描 b 的所有引用”。如果后续还需要扫描 `b`，就必须保证这份待办能被执行，否则 `c` 可能没有机会被发现。\[1]\[2]

用三色标记的概念描述，灰色对象是 “已发现但相关扫描尚未完成”，黑色对象是 “相关扫描已完成”。JDK17 G1 的标记位图本身并不分别编码灰、黑两种状态；bit、扫描进度及待扫描任务一起构成完整的标记状态。\[2]

> 标记位图保存已发现的结果；本地任务队列和全局 Mark Stack 保存显式待办。Mark Stack 不存对象副本，也不是 Java 方法调用栈。

### 本地队列与全局栈是两级结构

每个标记 worker 的 `G1CMTask` 持有一个 `G1CMTaskQueue`。需要显式排队的任务优先进入本地队列，worker 从中取出任务进行扫描，空闲 worker 可以通过工作窃取分担任务。\[1]\[2]

`G1CMMarkStack` 是共享的溢出任务存储：本地队列放不下时，把一批任务转移到全局栈；之后 worker 再取一批到本地队列继续处理。相关方法为 `move_entries_to_global_stack()` 和 `get_entries_from_global_stack()`。\[2]



```
对象扫描 / SATB 条目处理 / 引用处理的 keep-alive
                   |
                   v
             本地 G1CMTaskQueue
                   |
          任务积压时按批转移
                   v
           全局 G1CMMarkStack
                   |
          worker 按批取回本地
                   v
             继续扫描对象图
```

条目类型 `G1TaskQueueEntry` 可以表示一个对象地址，也可以表示对象数组的分段扫描 / 续扫地址。它不是来源 card 的索引，也不是 Reference 对象的 discovered 链。\[1]

### 为什么不是每个标记对象都入栈？

G1 也会按堆地址扫描标记位图。全局 `finger` 表示最后一个已领取 Region 的结束位置，本地 `finger` 表示 worker 在当前 Region 中的扫描位置。这是扫描 / 调度进度，不是 TAMS；TAMS 是标记开始时的分配边界。\[1]\[3]

如果新标记对象位于之后仍会扫描到的区域，位图扫描可以发现它，不一定需要显式入队；如果它位于可能已经扫描过去的区域，就需要留下任务，避免只置 bit 却没有扫描它的后继引用。`make_reference_grey()` 结合全局及本地 finger 判断是否需要 push。\[3]

因此 Mark Stack 压力不能简单由存活对象总数推算。更关键的是某个时刻积压了多少显式扫描任务、对象图产生任务的速度与 worker 消费速度，以及任务位于扫描进度的什么位置。对象图很深不必然造成同等规模的待办积压。\[2]\[3]

### 全局 Mark Stack 的 chunk 管理

上游 JDK17u 的旧实现把 native backing memory 划成固定大小的 `TaskQueueEntryChunk`。每个 chunk 有一个 `next` 指针和 1023 个任务槽位；在 64 位、指针和条目均为 8 字节的条件下，一个 chunk 为 8 KiB。不足一整块时，以空条目标记有效任务结束。\[1]\[2]



| 字段                    | 含义                       |
| --------------------- | ------------------------ |
| `_base`               | backing memory 起始地址      |
| `_chunk_capacity`     | 当前可提供的 chunk 数量          |
| `_max_chunk_capacity` | 最大允许的 chunk 容量           |
| `_chunk_list`         | 当前保存待扫描任务的 chunk 链       |
| `_free_list`          | 可复用的空闲 chunk 链           |
| `_hwm`                | 已从 backing memory 领取到的位置 |

申请 chunk 时先尝试复用 free list，再从 backing memory 领取；两者都不能满足时，`par_push_chunk()` 返回失败。弹出一个 chunk 的任务后，该 chunk 回到 free list，而不是永久保留全部历史任务。全局 push 失败会设置 `has_overflown`。\[1]\[2]

这里的溢出是 GC native 任务存储容量不足，不是 `StackOverflowError`，也不直接证明 Java 堆已经耗尽。\[1]\[2]

## MarkStackSize 的单位与实际内存开销

相关参数主要有两个，以下是上游 JDK17u 参数声明摘录：\[4]



```
product(size_t, MarkStackSizeMax, NOT_LP64(4*M) LP64_ONLY(512*M),
        "Maximum size of marking stack")
        range(1, (max_jint - 1))

product(size_t, MarkStackSize, NOT_LP64(32*K) LP64_ONLY(4*M),
        "Size of marking stack")
        constraint(MarkStackSizeConstraintFunc,AfterErgo)
```



* `MarkStackSize`：初始容量参数。

* `MarkStackSizeMax`：允许增长到的容量上限。

* 初始容量必须不超过最大容量；参数范围、chunk 对齐和 ergonomics 会影响最终值。\[1]\[2]\[5]

\*\* 在这里，两者按任务条目容量解释，不是直接按字节解释。\*\* 初始化接口接收 `number of oops`，随后换算成 chunk 数量。`M` 只是数值的倍数后缀，不能因为形式与 `-Xmx` 相似，就把单位理解为 MiB。\[1]\[2]

在 64 位、条目大小为 8 字节的前提下：



| 参数示例                 | 容量参数含义               | backing memory 量级 |
| -------------------- | -------------------- | ----------------- |
| `MarkStackSize=4M`   | 约 4 × 2^20 个指针大小槽位   | 约 32 MiB          |
| `MarkStackSize=128M` | 约 128 × 2^20 个指针大小槽位 | 约 1 GiB           |

chunk 头占用部分槽位，分配还受对齐影响，因此上表不是精确可容纳对象数量或进程 RSS。默认声明的 64 位初始值为 `4*M`，但最终初始值还可能根据并发标记线程数调整。\[1]\[2]\[4]\[5]

## 普通标记溢出与引用处理溢出不同

普通标记路径允许以已有位图为基础重启：标记 worker 在同步屏障处停止，清空相关待办、重置 finger，尝试扩大全局栈，然后重新扫描已标记对象，重新生成必要的后继扫描任务。这里不是清空位图、从零重新发现所有对象。\[1]\[2]

例如 “扫描 b” 的任务没保存成功，但 `b` 的 bit 已经是 1；重扫位图可以再次遇到 `b`，扫描它并发现 `c`。旧实现的 `resize()` 要求栈为空，扩容是在协调后的重启路径中进行的，不是每次 push 失败都原地扩大一个非空栈。\[2]

Remark 的 `Finalize Marking` 若溢出，也可以中止收尾并重启并发标记。**并不是 Remark 的任何位置溢出都会 fatal；现场的关键区别是已经进入 Reference Processing。**\[2]

## 为什么 JVM 选择直接崩溃

### 引用处理为什么还需要标记？

`weak_refs_work()` 会驱动 Soft、Weak、Final、Phantom 等引用处理，而不只处理 Java `WeakReference`。其中，软引用策略决定保留 referent，以及终结引用处理需要保留 referent 及其后继对象，都可能产生此前尚未完成标记的一整片对象图。JDK-8202049 明确指出，发现此前未知的需保留对象主要发生在 soft-reference phase 1 和 finalizer-reference processing。\[6]\[7]

以终结引用为例，假设对象关系为：



```
FinalReference → f → a → b → c
```

普通强可达标记没有沿这条特殊引用保留 `f` 的整个对象图。引用处理为了后续终结操作决定保留 `f`，就必须继续扫描 `f`、`a`、`b`、`c`，形成完整的可达闭包。G1 使用 `G1CMKeepAliveAndDrainClosure` 和 `G1CMDrainMarkingStackClosure`，通过同一套标记任务、本地队列和全局栈完成这些工作。\[2]\[7]

因此，引用处理开始时 Mark Stack 为空，也不能保证它在该阶段不会再次积压。

### 溢出使可达闭包不完整

假设已经把 `a` 的 bit 设为 1，但 “扫描 a” 的任务在转移到全局栈时没有成功保存，`a` 指向的 `b` 就可能尚未被标记。后续 `is_alive(b)` 可能返回 false，尽管 `b` 属于需要保留的对象图。\[2]\[6]

\*\* 不是标记位图的内存被写坏了，而是本应产生的标记没有生成，位图不能再作为完整存活性结论使用。\*\* 后续若据此清除引用或进行其他处理，可能导致错误的存活判断。\[6]

引用处理还会修改 referent、discovered 链和待入队状态。此时不能简单丢掉任务、把 finger 倒回去并重扫堆，以为之前的引用处理决定可以无条件重做。JDK-8280087 明确要求该场景的扩容不能依赖堆重扫，因为重扫会导致引用处理错误。\[7]\[8]

因此，JDK-8202049 对应的处理采用 fail-fast：在引用处理期间发生溢出且无法安全恢复时终止 JVM，而不是继续使用不完整的标记结果。\[2]\[6]\[8]

对应逻辑可以简化理解为：



```
if (has_overflown()) {
  // 引用处理的可达闭包不完整，不能继续相信 is_alive。
  fatal("Overflow during reference processing, can not continue. "
        "Please increase MarkStackSizeMax and restart.");
  return;
}
```

上面是便于说明的简化代码，错误文字保留现场日志版本；不同更新版的诊断信息可能不同。现场 fatal 栈并不能单独确定是 SoftReference 还是 FinalReference 路径产生了任务峰值，需要结合引用处理子阶段日志、对象图或复现进一步判断。

## 为什么调大 MarkStackSizeMax 不一定有效

问题日志建议增大 `MarkStackSizeMax`，但实际验证中，即使把该参数显著调大，问题仍可能复现。

关键原因是：

> `MarkStackSizeMax`
>
>  只是 Mark Stack 可以扩展到的上限；如果当前 JDK 实现没有在该路径上触发扩容，那么调大上限并不会增加实际可用容量。

换句话说，在这条没有现场扩容能力的旧路径中，问题可能发生在当前容量耗尽时，而不是达到 `MarkStackSizeMax` 之后。普通并发标记如果此前发生过溢出重启，仍可能利用 Max 扩容，所以不能把它概括为 “Max 在整个 G1 中都无效”。\[2]\[8]

旧实现的 `par_push_chunk()` 没有在申请新 chunk 失败时现场扩容；`resize()` 又要求栈为空，并替换旧 backing memory。要保留引用处理中的现有任务，不能仅在 push 失败处直接调用原有 `expand()`。\[2]

这类问题容易造成排查误区：



1. 日志提示 `increase MarkStackSizeMax`；

2. 运维或业务侧调大该参数；

3. 问题仍然复现；

4. 继续增大参数，但收益有限甚至没有收益。

因此，在分析 JVM 参数时，需要区分：



* 参数是否只是一个上限；

* 实现路径是否真的会使用这个上限；

* 溢出发生时是否存在动态扩容逻辑；

* 扩容失败后是否有可靠的降级或重试机制。

## 更合理的修复方向：引用处理期间动态扩容

这不是只停留在设想中的方案。JDK-8280087 已在主线实现引用处理期间按需扩大全局 Mark Stack，JDK23 发布说明也列出了这一改进。\[8]\[9]

核心要求是：



1. 引用处理开始时启用允许现场增长的模式。

2. free list 无可复用 chunk、当前 backing storage 不足时，尝试增加底层存储。

3. 保留已有 chunk 和任务，不清空栈，也不重新扫描堆。

4. 扩容成功后继续处理；达到容量限制或 native 内存分配失败时，仍可能失败。\[8]\[10]\[11]

其中最重要的不是 “有一个 expand 函数”，而是能否在**不丢弃现有任务、不依赖重扫**的前提下增长。修复中的 `weak_refs_work()` 调用 `set_should_grow()`，让 `ChunkAllocator::allocate_new_chunk()` 在相应模式下尝试扩容；普通可重启的标记路径仍可采用另一种策略。\[10]\[11]

## ChunkAllocator 的设计思路

需要区分两层单位：



* **chunk**：固定大小的任务块，一个 chunk 保存一批 `G1TaskQueueEntry`。

* **bucket**：为许多个 chunk 提供底层内存的一段数组。

修复中的 ChunkAllocator 使用 “数组的数组” 组织 backing storage。已有 bucket 的地址不变，增长时只分配新的 bucket，因此无需复制已有 chunk，也不会因替换旧映射而丢弃非空栈中的任务。\[10]\[11]

设初始容量为 N 个 chunk，N 是 2 的幂。该修复版本中的 bucket 布局为：\[10]



```
bucket[0]：N 个 chunk       累计容量 N
bucket[1]：N 个 chunk       累计容量 2N
bucket[2]：2N 个 chunk      累计容量 4N
bucket[3]：4N 个 chunk      累计容量 8N
...
```

\*\* 翻倍的是累计容量；各 bucket 的大小是 N、N、2N、4N……，不是 N、2N、4N、8N。\*\* 最后一个 bucket 还可能根据最大容量裁剪。\[10]\[11]

全局 chunk 下标可以通过高位定位 bucket，再计算 bucket 内偏移。例如 N=4，bucket 0 保存下标 0–3，bucket 1 保存 4–7，bucket 2 保存 8–15。全局下标 10 对应 bucket 2 的偏移 2。这是对索引公式的示例推演，不是现场内存 dump。\[10]

扩容需要分配额外 native 内存，仍可能失败；“不复制旧数据” 不等于零成本或无限容量。其价值是让引用处理能够保留现有待办，并继续完成可达闭包。\[8]\[11]

## 临时规避与长期修复

针对这类问题，可以分为临时规避和长期修复两类方案。

### 临时规避

对于引用处理期间无法现场扩容的旧实现，可以在压测和 native 内存预算允许的前提下，评估增大初始 `MarkStackSize`；同时保证它不超过 `MarkStackSizeMax`。这能增加启动时实际可用的全局任务存储，但不是根治，也不能保证任何对象图都不会溢出。\[1]\[2]\[8]

原先使用的参数示例为：



```
-XX:MarkStackSize=128M
```

\*\* 这是容量单位说明用的示例，不是通用推荐值。\*\* 在前述 64 位条目模型下，它对应约 1 GiB backing memory，而不是 128 MiB。采用前必须核对最终参数、chunk 对齐、容器 / 进程 native 内存预算，并通过复现或压力测试验证收益，不能只看到 fatal 的建议就不断增大 Max。\[1]\[2]\[5]

### 长期修复

长期方案是采用包含 JDK-8280087 改进及相关后续修正的受支持构建，或者经验证后将补丁移植到维护分支。该改进进入了 JDK23 主线，但具体 JDK17 更新版或定制发行版是否包含回移，必须核对构建与补丁，不能只根据大版本号判断。\[8]\[9]

修复后的预期行为是：



* 正常情况下使用较小的初始容量。

* 引用处理期间任务积压时，在不丢现有任务的前提下按需增长。

* 达到容量限制或 native 内存分配失败时，仍可能进入 fatal，而不是保证不再溢出。\[10]\[11]

修复改善的是容量管理和恢复路径，不改变 “引用处理必须完成所需可达闭包” 这个正确性要求。

## 排查建议

如果线上遇到类似问题，可以按以下顺序排查：



1. **确认崩溃阶段**：区分 Remark 的 Finalize Marking 与 Reference Processing；检查 `G1ConcurrentMark::weak_refs_work` 和 fatal 信息。

2. **确认构建与 GC 类型**：记录完整 JDK 构建号、发行版和 G1 配置，不把大版本号当作补丁覆盖证据。

3. **检查实际容量**：同时核对 `MarkStackSize`、`MarkStackSizeMax`、初始化 chunk 数量及扩容日志，注意容量参数不是字节单位。\[1]\[2]\[5]

4. **定位任务来源**：结合 Reference Processing 的 Soft/Final 子阶段、引用数量和对象图复现判断峰值来源；仅凭汇总调用栈不能定性为普通 WeakReference 过多。\[6]\[7]

5. **检查扩容路径**：确认是否包含引用处理期间保留现有任务的动态扩容能力，以及相关后续修正。\[8]

6. **评估临时参数**：在不能立即修复时，通过压力测试评估初始容量，并同步评估 native 内存预算。

7. **验证长期修复**：针对原复现及高峰负载验证标记闭包正确性、扩容行为、native 内存开销和暂停时间。

## 小结

这次故障定位到 Remark 的 Reference Processing：该阶段为了保留新的对象图，需要继续产生和消费标记任务；一旦全局 Mark Stack 溢出且不能安全恢复，可达闭包就可能不完整，后续 `is_alive` 不再可靠，所以 JVM 主动 fail-fast。\[2]\[6]

理解这个问题需要区分三组概念：



* **标记与扫描**：bit 为 1 不等于后继引用已经扫描完；队列和栈承载未完成的工作。

* **当前容量与最大容量**：Max 是上限，不是引用处理阶段自动可用的空间；容量参数按任务条目解释，不能直接当成字节数。

* **重扫恢复与现场增长**：普通标记可以保留位图、重置进度并重扫；引用处理必须保留现有任务和处理状态，不能直接套用同样的恢复方式。\[1]\[2]\[8]

短期规避是评估更大的初始容量及 native 内存成本；长期改进是采用包含引用处理期间按需扩容及后续修正的构建。动态扩容降低过早失败的概率，但达到容量限制或分配失败时仍可能溢出。\[8]\[11]

## 参考资料

下列链接分别对应文中的来源编号。JDK17u 的 `master` 是移动分支；涉及旧实现的说明以本次读取到的代码为依据，精确现场对照仍需使用对应 tag/commit 或发行版源码。



1. [JDK17u：G1TaskQueueEntry、G1CMMarkStack 与 G1CMTask 定义](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/g1/g1ConcurrentMark.hpp)

2. [JDK17u：chunk 管理、溢出重启和引用处理实现](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/g1/g1ConcurrentMark.cpp)

3. [JDK17u：make\_reference\_grey 与 finger 判断](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/g1/g1ConcurrentMark.inline.hpp)

4. [JDK17u：MarkStackSize / MarkStackSizeMax 参数声明](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/shared/gc_globals.hpp)

5. [JDK17u：初始 Mark Stack 容量的 ergonomics](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/g1/g1Arguments.cpp)

6. [JDK-8202049：ReferenceProcessor 不处理 mark stack overflow](https://bugs.openjdk.org/browse/JDK-8202049)

7. [JDK17u：Soft/Weak/Final/Phantom 引用处理](https://raw.githubusercontent.com/openjdk/jdk17u/master/src/hotspot/share/gc/shared/referenceProcessor.cpp)

8. [JDK-8280087：更稳健地处理引用阶段的 mark stack 不足](https://bugs.openjdk.org/browse/JDK-8280087)

9. [JDK23 发布说明：G1 在引用处理中增长 Mark Stack](https://www.oracle.com/java/technologies/javase/23-relnote-issues.html)

10. [JDK-8280087 主线修复：ChunkAllocator 定义与 bucket 索引](https://raw.githubusercontent.com/openjdk/jdk/f696796e/src/hotspot/share/gc/g1/g1ConcurrentMark.hpp)

11. [JDK-8280087 主线修复：分配、增长和 should\_grow 路径](https://raw.githubusercontent.com/openjdk/jdk/f696796e/src/hotspot/share/gc/g1/g1ConcurrentMark.cpp)