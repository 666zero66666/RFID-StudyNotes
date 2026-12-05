---
type: paper-note
created: 2026-12-04
status: 摘要已读
category: D
year: 2021
author_focus: 刘佳
tags:
  - paper
  - RFID
  - 刘佳
---
# Thermotag: Item-level Temperature Sensing with a Passive RFID Tag

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Thermotag: Item-level Temperature Sensing with a Passive RFID Tag
- 作者：Xingyu Chen, Jia Liu, Fu Xiao, Shigang Chen, Lijun Chen
- 年份 / 版本：2021，ACM MobiSys
- 研究主题：无源温度感知
- 原文：[[论文/02 文献原文/D/Chen-2021-Thermotag.pdf|本地 PDF（12 页）]]
- [发表信息或作者主页](https://doi.org/10.1145/3458864.3467879) · [公开 PDF 地址](https://cs.nju.edu.cn/liujia/papers/mobisys21-themotag.pdf)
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

用普通无源 RFID 标签估计物体温度，减少对专用电池传感器的依赖。

### 方法概览

利用芯片二极管的温度相关性，通过易失状态测量放电持续时间并映射到温度。

### 证据及待核实点

作者报告商用系统原型；摘要称 0–85°C 实验范围平均误差 2.7°C，须查实验条件。

### 局限与复现疑问

**分析判断：**芯片差异、校准和环境变化可能影响映射；温度范围与误差属于作者的特定实验条件。

- [ ] 精读方法、实验设置与对照，补充页码和可复现参数。
- 关联：[[论文/00 RFID文献分类与目录/07 刘佳老师 RFID论文专题目录|刘佳老师 RFID 论文专题目录]]
