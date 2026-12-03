---
title: "6.824 第 01 讲 · 分布式系统导论"
type: "course-note"
project: "distributed-systems"
repo: "lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-"
source_revision: "9330ae470695f94ac766734116adc4b31deba5a8"
source_url: "https://github.com/lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-/blob/9330ae470695f94ac766734116adc4b31deba5a8/Lecture%2001%20Introduction.srt"
lecture: "01"
status: "draft"
---

# 6.824 第 01 讲 · 分布式系统导论

复制这页并更换讲次时，同步更新标题、来源链接、提交和时间码。

## 学习问题

分布式系统中的多台计算机怎样协作完成一件事？

## 片段与理解

- `00:00:14,639–00:00:26,190`（SRT 第 3–4 条）。这一段从网络协作入手介绍分布式系统。[第 01 讲字幕](https://github.com/lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-/blob/9330ae470695f94ac766734116adc4b31deba5a8/Lecture%2001%20Introduction.srt)
- 自己的例子。两台机器各统计一份日志中的访问次数，把结果发给汇总节点，三者一起得出总数。

## 待复核

- [ ] 当其中一台机器暂时无法响应时，汇总节点怎样区分迟到与失败？
- [ ] 用下一讲的 RPC 讨论说明客户端超时可能带来的歧义。[第 02 讲字幕](https://github.com/lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-/blob/9330ae470695f94ac766734116adc4b31deba5a8/Lecture%2002%20RPC%20and%20Threads.srt)

## 课程资源

从课程主页的往期入口查看 2020 学期，并按讲次定位录像或阅读材料。[MIT CSAIL 课程主页](https://pdos.csail.mit.edu/6.824/)
