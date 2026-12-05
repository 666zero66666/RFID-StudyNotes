---
type: paper-note
created: 2026-12-04
status: 摘要已读
category: D
year: 2017
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Tag-Compass: Determining the Spatial Direction of an Object with Small Dimensions

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Tag-Compass: Determining the Spatial Direction of an Object with Small Dimensions
- 作者：Jia Liu, Min Chen, Shigang Chen, Qingfeng Pan, Lijun Chen
- 年份 / 版本：2017，IEEE INFOCOM
- 研究主题：标签方向与极化
- 原文：[[论文/02 文献原文/D/Liu-2017-Tag Compass.pdf|本地 PDF（9 页）]]
- [发表信息或作者主页](https://doi.org/10.1109/INFOCOM.2017.8057159) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/infocom17_tag_compass.pdf)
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

推断小物体上单个 RFID 标签的空间方向。

### 方法概览

利用标签与读写器天线的极化失配造成的信号强度变化，拟合方向。

### 证据及待核实点

作者报告原型实验，在已知和未知标签位置条件下分别评估方向误差，数值见第 1 页摘要。

### 局限与复现疑问

**分析判断：**RSSI 同时受距离、多径、标签姿态影响；需要校准和位置条件，不能将方向误差直接等同位置误差。

- [ ] 精读方法、实验设置与对照，补充页码和可复现参数。
- 关联：[[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]
