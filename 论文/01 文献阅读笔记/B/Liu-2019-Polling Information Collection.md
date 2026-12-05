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
# Efficient Polling-Based Information Collection in RFID Systems

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Efficient Polling-Based Information Collection in RFID Systems
- 作者：Jia Liu, Bin Xiao, Xuan Liu, Kai Bu, Lijun Chen, Changhai Nie
- 年份 / 版本：2019，IEEE ACM Transactions on Networking
- 研究主题：轮询信息采集；关联 2016 ICPP 论文，差异待核实
- 原文：[[论文/02 文献原文/B/Liu-2019-Polling Information Collection.pdf|本地 PDF（14 页）]]
- [发表信息或作者主页](https://cs.nju.edu.cn/liujia/publication.htm) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/tnet19_polling.pdf)
- 下载 / 检查：下载成功；可解析且首页标题匹配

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
> 本笔记为批量泛读：核对摘要、问题或方法及实验相关段落；不是十二步精读。页码均为本地 PDF 页序。原文定位：第 1 页摘要；第 10 页仿真设置；第 12 页结果。

### 研究问题与输出

用轮询收集标签信息，减少每次选择所需的长标识符和重复传输。

### 方法和关键假设

论文从 HPP 哈希索引、TPP 树形前缀复用推进至增量轮询 IPP，并分析通信差错。

### 证据与结果

MATLAB 仿真 100 次；1 万标签、1 bit 情况下 IPP 3.84 秒、MIC 5.14 秒。

### 局限与复现提示

**分析判断：**协议依赖标签执行哈希等能力；实验是仿真，尚不能据此断言商用 Gen2 无修改实现。

### 与当前研究的关系

- 将本文的任务输出、标签能力和评价条件与 [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]中相近论文对齐；不要直接比较不同任务的时延。
- [ ] 精读方法和实验章节，补充设备、参数与可复现实验。
