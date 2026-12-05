---
type: paper-note
created: 2026-12-04
status: 摘要已读
category: C
year: 2022
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# SAH: Fine-grained RFID Localization with Antenna Calibration

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：SAH: Fine-grained RFID Localization with Antenna Calibration
- 作者：Xu Zhang, Jia Liu, Xingyu Chen, Wenjie Li, Lijun Chen
- 年份 / 版本：2022，IEEE INFOCOM
- 研究主题：天线相位中心标定与定位
- 原文：[[论文/02 文献原文/C/Zhang-2022-SAH RFID Localization.pdf|本地 PDF（9 页）]]
- [发表信息或作者主页](https://cs.nju.edu.cn/liujia/publication.htm) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/infocom22_SAH.pdf)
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

## 原文初读（摘要级）

> [!warning] 阅读状态
> 本节主要依据本地 PDF 第 1 页摘要及少量注明的实验页面；方法细节与结果边界尚未完整核实，暂不标记为泛读或精读。

### 研究问题

天线相位中心和硬件相位偏移不准确会损害精细定位。

### 方法概览

SAH 对相位数据进行对齐，联合估计相位中心与偏移，并构造定位全息图。

### 证据及待核实点

作者用商用设备和单天线实验；第 8 页考察径向距离与轨迹长度。

### 局限与复现疑问

**分析判断：**需已知运动轨迹用于校准；多径、路径长度和相位模糊影响结果。

- [ ] 精读方法、实验设置与对照，补充页码和可复现参数。
- 关联：[[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]
