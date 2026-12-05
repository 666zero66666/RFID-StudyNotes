---
type: paper-note
created: 2026-12-04
status: 已泛读
category: B
year: 2016
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Efficient RFID Grouping Protocols

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Efficient RFID Grouping Protocols
- 作者：Jia Liu, Min Chen, Bin Xiao, Feng Zhu, Shigang Chen, Lijun Chen
- 年份 / 版本：2016，IEEE ACM Transactions on Networking
- 研究主题：分组，关联 2015 INFOCOM 会议论文，差异待精读
- 原文：[[论文/02 文献原文/B/Liu-2016-Efficient RFID Grouping.pdf|本地 PDF（14 页）]]
- [发表信息或作者主页](https://doi.org/10.1109/TNET.2016.2514361) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/Grouping_TNET16.pdf)
- 下载 / 检查：下载成功；可解析且人工核对首页标题匹配

## 研究问题

- 待读：明确输入、输出和应用场景。

## 核心方法

- 系统模型 / 标准兼容性 / 假设 / 步骤：待读后补充。

## 实验与结果

- 设备、规模、基线、指标、结论和限制：待读后补充并记录页码。

## 和我的课题的关系

- 可借鉴、可质疑与可延展：待补充。

## 疑问清单

- [ ] 核对会议与期刊版本、硬件约束和结果。

## 相关笔记

- [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]
- [[论文/00 RFID文献分类与目录/00 文献总目录|RFID 文献总目录]]

## 原文泛读（基于 PDF）

> [!note] 阅读范围
> 本笔记为批量泛读：核对摘要、问题或方法及实验相关段落；不是十二步精读。页码均为本地 PDF 页序。原文定位：第 1 页摘要；第 11–12 页 Fig. 9–10。

### 研究问题与输出

按预先给定的划分给 RFID 标签分配组标识，支持后续组操作。

### 方法和关键假设

依次提出 EPG、基于 Bloom filter 的 FIG、并发 CCG 和针对大组的 E-CCG；利用过滤或并发减少逐一传输。

### 证据与结果

作者以仿真比较分组时延；PDF 第 12 页给出某组大小 5000 时 E-CCG 比 CCG 降低超过 40% 的例子。

### 局限与复现提示

**分析判断：**期刊版模型涉及标签分组状态和处理能力；不能据“类 C1G2 时序”直接声称其可在普通商用标签上部署。

### 与当前研究的关系

- 将本文的任务输出、标签能力和评价条件与 [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]中相近论文对齐；不要直接比较不同任务的时延。
- [ ] 精读方法和实验章节，补充设备、参数与可复现实验。
