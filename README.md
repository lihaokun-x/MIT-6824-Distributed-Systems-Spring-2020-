# MIT 6.824 分布式系统 · 2020 春季字幕归档

这里归档了 2020 年春季 MIT 6.824 分布式系统课程第 01 至 18 讲的 SRT 字幕。按讲次查找文件，配合对应的视频阅读，并在笔记中保留字幕版本和时间范围。

- 从 [课程索引](./docs/course-index.md) 选择讲次。每行提供字幕和一个复习问题。
- 从 [学习路线](./docs/study-path.md) 按问题选课。用两道例题演算任务重试、日志冲突和提交边界。
- 从 [Obsidian 笔记样例](./obsidian/starter-note.md) 开始记录。把该 Markdown 文件复制到 Vault，再改写标题、来源和正文。

## 如何使用字幕

1. 在课程索引中打开对应的 SRT，确认讲次和标题。
2. 在视频播放器中载入该字幕，或直接用文本编辑器打开 SRT。用时间码定位片段，核对该片段与视频内容是否对应。
3. 记录理解和疑问时，注明讲次、时间范围和来源链接。引用时可在 GitHub 文件页按 `y` 固定当前提交，再复制链接。

按讲次从 2020 春季录像列表定位视频。课程主页保留往期网站入口。[2020 春季课程录像](https://www.youtube.com/playlist?list=PLrw6a1wE39_tb2fErI4-WkMbsvGQk9_UB) · [MIT CSAIL 课程主页](https://pdos.csail.mit.edu/6.824/)

## 先做两道题

- 第 01 讲。三个输入分片做词频统计，一个 Map worker 在任务完成后失联。逐项判断哪些输出要重算，再用单机计数复算结果。[MapReduce 工作节点失联](./examples/mapreduce-worker-failure.md)
- 第 06–07 讲。三台服务器各自保存不同日志。逐次填写 `AppendEntries` 的前缀检查，找出旧任期条目进入已提交前缀的时点。[Raft 日志冲突与提交](./examples/raft-log-repair.md)
