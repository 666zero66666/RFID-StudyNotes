---
type: paper-note
created: 2026-12-04
status: 已泛读
category: B
year: 2020
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Retwork: Exploring Reader Network with COTS RFID Systems

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Retwork: Exploring Reader Network with COTS RFID Systems
- 作者：Jia Liu, Xingyu Chen, Shigang Chen, Wei Wang, Dong Jiang, Lijun Chen
- 年份 / 版本：2020，USENIX ATC
- 研究主题：商用多读写器干扰关系
- 原文：[[论文/02 文献原文/B/Liu-2020-Retwork.pdf|本地 PDF（9 页）]]
- [发表信息或作者主页](https://www.usenix.org/conference/atc20/presentation/liu-jia) · [公开 PDF 地址](https://www.usenix.org/system/files/atc20-liu-jia_0.pdf)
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
> 本笔记为批量泛读：核对摘要、问题或方法及实验相关段落；不是十二步精读。页码均为本地 PDF 页序。原文定位：PDF 第 2 页摘要；第 6 页协议流程。

### 研究问题与输出

多读写器部署中需要获知读写器之间的争用关系，以便进行调度。

### 方法和关键假设

Retwork 利用标签 inventoried flag，在一读写器设置状态后由另一读写器查询，据此推断覆盖关系并构造网络。

### 证据与结果

论文在 8000 个商用标签原型上与替代方案比较通信开销。

### 局限与复现提示

**分析判断：**读写器争用与标签覆盖重叠的对应关系依赖部署模型；真实漏读、隐藏终端和标签状态持续性需验证。

### 与当前研究的关系

- 将本文的任务输出、标签能力和评价条件与 [[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]中相近论文对齐；不要直接比较不同任务的时延。
- [ ] 精读方法和实验章节，补充设备、参数与可复现实验。
