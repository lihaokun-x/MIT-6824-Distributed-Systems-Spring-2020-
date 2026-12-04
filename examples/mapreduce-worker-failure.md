# MapReduce 工作节点失联后怎样恢复

这道自编题延续第 01 讲的词频例子。先算一次无故障的结果，再在 Map 结束、Reduce 尚未全部结束时插入一次故障。题设采用 Dean 和 Ghemawat 论文中的实现，Map 中间文件位于执行机器本地，Reduce 的已完成输出位于全局文件系统。[第 01 讲录像](https://www.youtube.com/watch?v=cQP8WApzIQQ) · [MapReduce 原论文 §3.1–3.3](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf#page=3)

## 题目

每个 Map 任务读取一个分片，每个单词发出一条 `(word, 1)`。分区规则固定，`tea` 和 `rice` 交给 `R0`，`soup` 交给 `R1`。Reduce 对同一个词的值求和。输入文件在 Map worker 失联后仍可读取。

| Map 任务 | 执行节点 | 原始输入 |
| --- | --- | --- |
| M0 | W0 | `tea rice tea` |
| M1 | W1 | `rice soup` |
| M2 | W2 | `tea soup rice` |

1. 写出每个 Map 任务交给两个分区的键值对，算出两个 Reduce 输出文件。
2. 三个 Map 任务已报告完成。`R1` 已读完它的三个输入分区并写完输出，`R0` 读到了 `M0` 和 `M2` 的分区。此时 `W1` 失联，本地文件无法读取，调度节点也已将它判为失败。假定其他任务和文件可用。标出要重跑的任务、会改变的输出位置，以及 `R0` 等待的输入。
3. 如果 `R0` 其实在失联前已经完整读取 `M1` 的旧副本，重新调度后它需要怎样计算？把旧副本与新副本都计入会得到什么结果？

## 解答

| Map 任务 | 给 R0 的中间输出 | 给 R1 的中间输出 |
| --- | --- | --- |
| M0 | `(tea, 1), (rice, 1), (tea, 1)` | 空 |
| M1 | `(rice, 1)` | `(soup, 1)` |
| M2 | `(tea, 1), (rice, 1)` | `(soup, 1)` |

无故障时 `R0` 写出 `rice=3, tea=3`，`R1` 写出 `soup=2`。分区规则保证同一个词只会进入一个 Reduce 任务，全部词频之和为 `3 + 3 + 2 = 8`。

| 故障后的步骤 | 发生的事 | 复算依据 |
| --- | --- | --- |
| 1. 判定 W1 失联 | 调度节点把已完成的 `M1` 重置为待调度。 | 报告完成时只登记了中间文件所在的位置，`R0` 仍需要文件中的数据。 |
| 2. 在新节点 W3 执行 M1 | `W3` 从原始输入重建两个分区，调度节点把新位置告知仍在运行的 Reduce。 | 同一份输入和确定性 Map 再次产生 `(rice, 1)` 与 `(soup, 1)`。 |
| 3. R0 从 W3 取回 M1 的对应分区 | 已经成功取回的 `M0`、`M2` 分区继续参与计算。 | 此时 `tea` 的三个单位计数来自 `M0`、`M2`，`rice` 分别从三个 Map 任务各取一个单位计数。 |
| 4. 作业完成 | `R0` 写出 `rice=3, tea=3`。`R1` 保留全局文件系统中的 `soup=2`。 | 两个输出文件合计仍为 8 个词。 |

若 `R0` 已完整取得旧分区，它可以保留该输入。统计时每个逻辑 Map 任务贡献一次。把 `M1` 的两个执行结果一起交给 `R0`，会使 `rice` 变成 4、全部词频之和变成 9。[MapReduce 原论文 §3.3 Worker Failure](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf#page=4)

### 用输入重算

以下 Python 片段只用标准库，分别对照直接计数、重算后只取一次和误计两次的输出。

```python
from collections import Counter

inputs = {
    "M0": "tea rice tea",
    "M1": "rice soup",
    "M2": "tea soup rice",
}
direct = Counter(word for text in inputs.values() for word in text.split())


def map_to_partitions(text):
    partitions = ([], [])
    for word in text.split():
        partition = 1 if word == "soup" else 0
        partitions[partition].append(word)
    return partitions


map_partitions = {task: map_to_partitions(text) for task, text in inputs.items()}
# W3 重新执行 M1 后，R0 仅采用新位置返回的分区。
new_m1_r0, _ = map_to_partitions(inputs["M1"])
r0 = Counter(map_partitions["M0"][0] + new_m1_r0 + map_partitions["M2"][0])
r1 = Counter(word for partitions in map_partitions.values() for word in partitions[1])
double_counted = r0 + r1 + Counter(map_partitions["M1"][0])

assert r0 == Counter(rice=3, tea=3)
assert r1 == Counter(soup=2)
assert r0 + r1 == direct
assert double_counted["rice"] == 4 and sum(double_counted.values()) == 9
print("R0", dict(sorted(r0.items())))
print("R1", dict(sorted(r1.items())))
```

```text
R0 {'rice': 3, 'tea': 3}
R1 {'soup': 2}
```

## 再改一个条件

**Reduce worker 在发布前也失联。** 假如承载 `R0` 的 worker 只写出了临时文件，未发布最终文件，调度节点会重跑整个 `R0`。新的 worker 先取各 Map 任务当前可用的分区，再重算。论文中 Reduce 的最终发布通过全局文件系统中的原子重命名完成。该规则约束最终文件，用户函数内写往外部系统的副作用需要由调用方另行处理。[MapReduce 原论文 §3.3 Semantics in the Presence of Failures](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf#page=5)

**同一输入在重跑时产生不同键。** 假设重跑 `M1` 时某个外部分类状态把 `rice` 改成了 `soup`，`M1` 在这次执行产生两个 `soup`。如果 `R1` 已保留旧执行对应的输出，而 `R0` 取新执行，最后会得到 `rice=2, tea=3, soup=2`，合计 7。若两个 Reduce 都采用新执行，结果应是 `rice=2, tea=3, soup=3`，合计 8。两种计算的差异说明了按分区使用不同执行结果时的边界。[MapReduce 原论文 §3.3 Semantics in the Presence of Failures](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf#page=5)

## 原文定位

- 第 01 讲 SRT 第 585–603 条（`00:51:48,510–00:53:35,529`）给出 Map 发出词频及 Reduce 按键分组的课堂例子。第 704–710 条（`01:04:02,750–01:04:46,819`）说明 Map 中间结果如何写入 worker 本地及移交给 Reduce。[固定版本字幕](https://github.com/lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-/blob/9330ae470695f94ac766734116adc4b31deba5a8/Lecture%2001%20Introduction.srt)
- 原论文 §2.1 给出词频程序，§3.3 描述 worker 失联后怎样重算以及不同执行的输出如何发布。本题的故障时间线和单词数据用于练习这些规则。[MapReduce 原论文与出版信息](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)

[返回学习路线](../docs/study-path.md) · [课程索引](../docs/course-index.md)
