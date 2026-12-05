---
type: paper-note
created: 2026-12-04
status: 摘要已读
category: B
year: 2014
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Efficient Distributed Query Processing in Large RFID-enabled Supply Chains

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Efficient Distributed Query Processing in Large RFID-enabled Supply Chains
- 作者：Jia Liu, Bin Xiao, Kai Bu, Lijun Chen
- 年份 / 版本：2014，IEEE INFOCOM
- 研究主题：供应链分布式查询
- 原文：[[论文/02 文献原文/B/Liu-2014-Distributed RFID Query.pdf|本地 PDF（9 页）]]
- [发表信息或作者主页](https://doi.org/10.1109/INFOCOM.2014.6847936) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/infocom14_supply_chain.pdf)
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

## 原文初读（摘要级）

> [!warning] 阅读状态
> 本节主要依据本地 PDF 第 1 页摘要及少量注明的实验页面；方法细节与结果边界尚未完整核实，暂不标记为泛读或精读。

### 研究问题

分布式供应链中压缩 RFID 记录并支持存在性和路径查询。

### 方法概览

利用 Bloom filter 组织分布式存储和查询，降低重复数据与本地查找开销。

### 证据及待核实点

作者报告理论和实验比较；第 8 页分析不同层数、误报率下的查询时间。

### 局限与复现疑问

**分析判断：**过滤器误报、节点通信、供应链结构和更新成本需要纳入系统性评估。

- [ ] 精读方法、实验设置与对照，补充页码和可复现参数。
- 关联：[[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]
