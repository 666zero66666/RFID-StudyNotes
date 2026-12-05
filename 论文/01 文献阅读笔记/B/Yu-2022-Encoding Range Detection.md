---
type: paper-note
created: 2026-12-04
status: 已泛读
category: B
year: 2022
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Encoding-based Range Detection in Commodity RFID Systems

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Encoding-based Range Detection in Commodity RFID Systems
- 作者：Xi Yu, Jia Liu, Shigeng Zhang, Xingyu Chen, Xu Zhang, Lijun Chen
- 年份 / 版本：2022，IEEE INFOCOM
- 研究主题：商用范围存在性检测与编码
- 原文：[[论文/02 文献原文/B/Yu-2022-Encoding Range Detection.pdf|本地 PDF（10 页）]]
- [发表信息或作者主页](https://cs.nju.edu.cn/liujia/publication.htm) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/infocom22_range.pdf)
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
> 本笔记为批量泛读：核对摘要、问题或方法及实验相关段落；不是十二步精读。页码均为本地 PDF 页序。原文定位：第 1 页摘要；第 7 页 §V 实验设置。

### 研究问题与输出

在商用标签数据中判断是否存在落入给定上下界内的目标；结果是存在性而非完整列表。

### 方法和关键假设

EnRQ 将数据编码为稀疏向量，用少量标准 Select 命令筛选目标，再查询其是否存在；存储开销与阈值编码方式相关。

### 证据与结果

作者使用 Alien ALR-F800 商用读写器和标签评估；以执行时间及 Select 开销对比。

### 局限与复现提示

**分析判断：**必须检查标签数据预编码、可用存储、读写器 Select 与标签漏读；不能把该方案等同于零准备开销的任意范围查询。

### 与当前研究的关系

- 将本文的任务输出、标签能力和评价条件与 [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]中相近论文对齐；不要直接比较不同任务的时延。
- [ ] 精读方法和实验章节，补充设备、参数与可复现实验。
