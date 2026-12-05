---
type: paper-note
created: 2026-12-04
status: 已泛读
category: B
year: 2019
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Efficient Information Sampling in Multi-Category RFID Systems

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Efficient Information Sampling in Multi-Category RFID Systems
- 作者：Jia Liu, Shigang Chen, Qingjun Xiao, Min Chen, Bin Xiao, Lijun Chen
- 年份 / 版本：2019，IEEE ACM Transactions on Networking
- 研究主题：多类别信息采样
- 原文：[[论文/02 文献原文/B/Liu-2019-Information Sampling.pdf|本地 PDF（14 页）]]
- [发表信息或作者主页](https://doi.org/10.1109/TNET.2018.2883508) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/tnet19_sampling.pdf)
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
> 本笔记为批量泛读：核对摘要、问题或方法及实验相关段落；不是十二步精读。页码均为本地 PDF 页序。原文定位：第 1 页摘要；第 9 页分析与 Fig. 10。

### 研究问题与输出

多类别 RFID 中各类别具有共同属性，目标是每类采集信息，而非逐个采集所有标签。

### 方法和关键假设

TPS 假设已知标签 ID 并先定位类别再隔离标签；BFS 放宽 ID 已知条件，以前进和后退的帧结构逐类采样。

### 证据与结果

论文分析并仿真两种方法；在所分析条件下，每类采样的标签数期望不超过约 1.45。

### 局限与复现提示

**分析判断：**假设同类信息相同、标签能够执行所需逻辑；物品属性差异或动态环境需要重新检验。

### 与当前研究的关系

- 将本文的任务输出、标签能力和评价条件与 [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]中相近论文对齐；不要直接比较不同任务的时延。
- [ ] 精读方法和实验章节，补充设备、参数与可复现实验。
