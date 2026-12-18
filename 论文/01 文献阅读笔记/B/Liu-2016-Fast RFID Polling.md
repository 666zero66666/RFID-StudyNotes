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
# Fast RFID Polling Protocols

> [!note] 文献入口
> 已核对刘佳老师参与署名；本文尚待精读，研究主题来自题名及公开摘要，具体假设、实验和结论需核验。

## 论文信息

- 标题：Fast RFID Polling Protocols
- 作者：Jia Liu, Bin Xiao, Xuan Liu, Lijun Chen
- 年份 / 版本：2016，IEEE ICPP
- 研究主题：轮询与信息采集；作者存储版本
- 原文：[[论文/02 文献原文/B/Liu-2016-Fast RFID Polling.pdf|本地 PDF（10 页）]]
- [发表信息或作者主页](https://doi.org/10.1109/ICPP.2016.42) · [公开 PDF 地址](https://ira.lib.polyu.edu.hk/bitstream/10397/105706/1/Xiao_Fast_Rfid_Polling.pdf)

## 研究问题



## 核心方法

- 系统模型 / 标准兼容性 / 假设 / 步骤：待读后补充。

## 实验与结果

- 设备、规模、基线、指标、结论和限制：待读后补充并记录页码。

## 和我的课题的关系

- 可借鉴、可质疑与可延展：待补充。

## 疑问清单

- [ ] 核对会议与期刊版本、硬件约束和结果。

## 相关笔记

- [[论文/00 RFID文献分类与目录/00 文献总目录#刘佳老师阅读路线|刘佳老师 RFID 论文专题目录]]
- [[论文/00 RFID文献分类与目录/00 文献总目录|RFID 文献总目录]]
## 原文精读记录


> 本节依据 [[论文/02 文献原文/B/Liu-2016-Fast RFID Polling.pdf|ICPP 2016 原文]]；页码为 PDF 页序。个人阅读状态保持“未读”。

# **论文精读：Fast RFID Polling Protocols**

## **0. 论文基本信息**

|项目|内容|
|---|---|
|论文标题|Fast RFID Polling Protocols|
|作者|Jia Liu、Bin Xiao、Xuan Liu、Lijun Chen|
|发表会议|IEEE ICPP 2016|
|研究方向|RFID、防碰撞协议、信息采集|
|核心技术|Hash、概率论、二叉前缀树、通信协议优化|
|研究方法|算法设计、数学分析、Java 仿真|
|核心贡献|将平均轮询向量从 96 bit 降低至约 3 bit|

这篇文章是刘佳老师早期关于 RFID 通信协议优化的研究。与之前阅读的 Tagoram、Thermotag 不同，这篇文章不涉及 RSSI、Phase、Doppler 等物理层感知技术，而是侧重于 **RFID 系统中的算法与通信效率优化**。

文章非常适合有数学背景的研究者阅读，因为其核心创新主要来自哈希函数、概率模型、树结构以及参数优化，而不是硬件设计。

本次按照你之前建立的 Research Paper Reading 框架进行精读，其中重点是第三至第七部分，即从已有方法出发重建研究思路、理解核心 Idea，并完成数学推导。

# **1. 研究背景与必要前置知识**

## **1.1 什么是 Polling？**

Polling（轮询）是一种由 Reader 主动发起、Tag 被动响应的通信机制。

假设仓库中存在四个 RFID 标签：

|标签|EPC（简化表示）|对应物品|
|---|---|---|
|A|00001001|商品 A|
|B|00001101|商品 B|
|C|10101101|商品 C|
|D|11001011|商品 D|

Reader 已经知道这四个标签的 EPC，但是希望获取它们当前的信息，例如：

- 标签是否仍然存在。
    
- 商品当前的温度。
    
- 标签连接的传感器数据。
    
- 标签内存中存储的信息。
    

传统轮询的过程为：

Reader 每次发送一个完整的标签 ID，只有对应的标签进行回复。

这种方法的好处是不存在标签之间的响应碰撞，但是通信开销比较大。

## **1.2 Polling Vector 是什么？**

Polling Vector（轮询向量）是本文最重要的概念。

它指的是：

**Reader 为了从所有标签中唯一指定某一个标签，需要广播的比特序列。**

在传统轮询协议 CPP（Conventional Polling Protocol）中，这个向量就是标签的 EPC ID。

因此，对于使用 96 bit EPC 的标签：

$$
w_{\mathrm{CPP}}=96
$$

如果存在 $n$ 个标签，那么仅仅用于指定标签身份所需要发送的比特数为：


$$
B_{\mathrm{CPP}}=96n
$$

例如，当标签数量为 10000 时：


$$
B_{\mathrm{CPP}}=960000\ \text{bit}
$$

这些比特还没有包含标签实际需要返回的信息。

这意味着 Reader 可能消耗大量时间在告诉标签“我要读取谁”，而不是读取数据本身。

## **1.3 Polling 与 ALOHA 的区别**

你之前学习 EPC Gen2 时接触过 Q Algorithm、随机 Slot 和防碰撞机制，这正是理解这篇论文的基础。

在 Framed Slotted ALOHA 中，每个标签随机选择一个时隙进行回复。

可能出现三种情况：

|Slot 类型|含义|是否有效|
|---|---|---|
|Empty Slot|没有标签回复|否|
|Singleton Slot|只有一个标签回复|是|
|Collision Slot|多个标签同时回复|否|

两类协议的主要区别如下：

|对比维度|ALOHA|传统 Polling|
|---|---|---|
|标签响应方式|随机选择时隙|Reader 指定|
|空闲时隙|存在|理想情况下不存在|
|碰撞时隙|存在|理想情况下不存在|
|标签身份选择开销|相对较低|较高|
|是否预先知道 EPC|不一定|本文假设已知|

因此，两种方法各有一个明显的问题：

ALOHA 浪费在无效时隙上，而传统 Polling 浪费在传输长 EPC 上。

本文希望同时解决这两个问题。

# **2. 研究问题、动机与实际价值**

## **2.1 论文解决的核心问题**

假设 Reader 已经知道通信范围内所有预期标签的 ID：


$$
\mathcal{T}=\{t_1,t_2,\ldots,t_n\}
$$

每个标签具有需要采集的信息：


$$
d_i\in\{0,1\}^{m}
$$

论文希望以尽可能短的时间采集：


$$
\{d_1,d_2,\ldots,d_n\}
$$

同时满足：

1. 每次轮询只允许一个标签回复。
    
2. 尽量不产生无效时隙。
    
3. 尽量减少 Reader 发送的比特数。
    
4. 在标签数量增加时保持良好的扩展性。
    

这里有一个非常重要的前提：

**Reader 事先知道所有预期标签的 ID。**

所以这不是一个发现未知标签身份的 Inventory 问题，而是一个针对已知标签集合的高效信息采集问题。

Liu-2016-Fast RFID Polling(1).pdf

## **2.2 为什么 Reader 的发送开销如此重要？**

RFID 通信的上下行速率并不一定相同。

论文仿真采用：

|通信方向|数据速率|每 bit 耗时|
|---|---|---|
|Reader → Tag|26.7 kbps|37.45 μs|
|Tag → Reader|40 kbps|25 μs|

假设 Reader 仅仅希望获取标签的 1 bit 信息，用于判断标签是否存在。

那么传统方法发送 96 bit EPC 需要：


$$
T_{\mathrm{ID}}=96\times37.45
$$


$$
=3595.2\ \mu s
$$

而标签返回 1 bit 信息仅需要：


$$
T_{\mathrm{data}}=25\ \mu s
$$

两者之比为：


$$
\frac{T_{\mathrm{ID}}}{T_{\mathrm{data}}} \approx143.8
$$

也就是说，用于指定标签的时间远远大于有效数据传输时间。

论文第一页之后的 Figure 1 展示了这一现象：轮询向量越长，单次数据采集时间越长，并且近似呈线性关系。

因此，作者认为优化 Reader 的下行通信开销具有很大的价值。

# **3. 已有研究及其不足**

在这篇文章之前，主要存在四类相关方法。

|方法|核心思想|主要不足|
|---|---|---|
|Framed Slotted ALOHA|随机分配时隙|存在空闲与碰撞时隙|
|CPP|发送完整 EPC|96 bit 通信开销|
|Coded Polling|利用 CRC 缩短轮询向量|仍需要约 48 bit|
|MIC|使用多个哈希函数减少无效时隙|仍有无效时隙及额外存储开销|

此前一些研究关注如何减少 Polling 的次数。

例如，先使用 ALOHA 读取大部分标签，再通过 Polling 处理发生碰撞的标签。

但是，即使减少了 Polling 的次数，每一次 Polling 仍然可能需要发送完整的 EPC。

这篇论文改变了优化方向。

此前的研究主要关注：


$$
\min N_{\mathrm{poll}}
$$

本文则重点关注：


$$
\min w_{\mathrm{poll}}
$$

如果总通信开销表示为：


$$
B=\sum_{i=1}^{N_{\mathrm{poll}}}w_i
$$

那么作者希望在保证每次轮询有效的情况下，直接减少每次轮询所需发送的比特数。

这就是本文与已有研究在问题定义上的主要区别。

# **4. 重建作者可能的研究思路**

以下是根据已有技术和论文动机重建的一条合理研究路径，而不是作者真实思考过程的记录。

## **4.1 第一步：真的需要完整 EPC 吗？**

假设整个仓库有 1000 个标签。

虽然每一个标签的 EPC 是 96 bit，但是 Reader 真正需要区分的只有 1000 个标签，而不是全部可能的 EPC 编码。

由于：


$$
2^{10}=1024
$$

理论上使用 10 bit 编号，就足以区分这 1000 个标签。

因此，自然会想到给每个标签重新分配一个临时编号。

|原始 EPC|临时编号|
|---|---|
|96 bit EPC A|0000000001|
|96 bit EPC B|0000000010|
|96 bit EPC C|0000000011|
|96 bit EPC D|0000000100|

Reader 后续只需要发送临时编号。

但是新的问题是：如何让每个标签知道自己的临时编号？

如果 Reader 必须逐一发送完整 EPC 并为其分配新编号，那么初始化过程仍然非常耗时。

## **4.2 第二步：能不能利用哈希函数自动生成临时编号？**

由于 Reader 和 Tag 都知道标签自身的 EPC，因此可以约定一个相同的哈希函数：


$$
H(r,\mathrm{ID})
$$

其中：

- $r$ 是 Reader 广播的随机种子。
    
- $\mathrm{ID}$ 是标签自身的 EPC。
    
- $H$ 是双方使用的相同哈希函数。
    

随后将哈希值映射到一个较小的编号空间：


$$
I=H(r,\mathrm{ID})\bmod 2^h
$$

Reader 只需要广播一次随机种子和参数 $h$，所有标签便可以独立计算自己的临时编号。

不再需要逐一分配编号。

这就是 HPP 的基本来源。

## **4.3 第三步：哈希冲突一定需要真的发生吗？**

普通的哈希方法存在冲突。

假设四个标签计算出：

|Tag|Hash Index|
|---|---|
|A|01|
|B|11|
|C|00|
|D|01|

A 和 D 获得了相同的编号。

按照传统 ALOHA 的思路，A 和 D 可能同时发送数据，导致碰撞。

但是本文的前提是 Reader 已经知道所有标签的 EPC。

因此，Reader 完全可以在通信之前计算所有标签的哈希结果。

它提前知道：

- 00 对应 C。
    
- 01 对应 A 和 D，存在冲突。
    
- 10 没有对应标签。
    
- 11 对应 B。
    

所以 Reader 没有必要广播 01 和 10，只需要广播 00 和 11。

**将无线信道中可能发生的碰撞，转化为 Reader 可以提前识别的计算问题。**

Reader 具备远高于普通 RFID Tag 的计算能力，因此这是一个很自然的系统设计方向。

## **4.4 第四步：标签数量增大怎么办？**

随着标签数量增加，哈希编号也会变长。


$$
h\approx\log_2 n
$$

例如：

|标签数量|所需编号长度|
|---|---|
|100|7 bit|
|1000|10 bit|
|10000|14 bit|
|100000|17 bit|
|1000000|20 bit|

虽然已经远远小于 96 bit，但依然随着标签数量增长。

因此可以进一步考虑：能否将大量标签划分成固定大小的小组，然后分别执行 HPP？

这就是 EHPP 的来源。

## **4.5 第五步：临时编号之间是否还存在冗余？**

假设需要轮询以下五个标签：

```
000
010
011
101
111
```

HPP 需要完整发送五个编号，共计 15 bit。

但是仔细观察：

- 010 与 011 只有最后一位不同。
    
- 101 与 111 共享第一位。
    
- 000 与 010 共享第一位。
    

如果标签能够记住 Reader 上一次广播的编号，那么 Reader 就没有必要每次都发送完整的编号。

它只需要广播变化的后缀部分。

于是，作者可以借助计算机科学中非常常见的数据结构 Trie（前缀树）来组织轮询顺序。

这就是最终的 TPP。

整个论文的研究思路可以概括为：

#chatgpt-mermaid-_r_p9_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_p9_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_p9_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_p9_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_p9_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_p9_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_p9_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_p9_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_p9_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_p9_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_p9_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_p9_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_p9_ p{margin:0;}#chatgpt-mermaid-_r_p9_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_p9_ .label text,#chatgpt-mermaid-_r_p9_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .node rect,#chatgpt-mermaid-_r_p9_ .node circle,#chatgpt-mermaid-_r_p9_ .node ellipse,#chatgpt-mermaid-_r_p9_ .node polygon,#chatgpt-mermaid-_r_p9_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .rough-node .label text,#chatgpt-mermaid-_r_p9_ .node .label text,#chatgpt-mermaid-_r_p9_ .image-shape .label,#chatgpt-mermaid-_r_p9_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_p9_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .rough-node .label,#chatgpt-mermaid-_r_p9_ .node .label,#chatgpt-mermaid-_r_p9_ .image-shape .label,#chatgpt-mermaid-_r_p9_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_p9_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_p9_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_p9_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_p9_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_p9_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_p9_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_p9_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_p9_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_p9_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_p9_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_p9_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_p9_ .icon-shape,#chatgpt-mermaid-_r_p9_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_p9_ .icon-shape p,#chatgpt-mermaid-_r_p9_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_p9_ .icon-shape .label rect,#chatgpt-mermaid-_r_p9_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_p9_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_p9_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_p9_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_p9_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_p9_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_p9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_p9_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_p9_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_p9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_p9_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_p9_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_p9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_p9_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_p9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_p9_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_p9_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_p9_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_p9_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_p9_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .node rect,#chatgpt-mermaid-_r_p9_ .node circle,#chatgpt-mermaid-_r_p9_ .node ellipse,#chatgpt-mermaid-_r_p9_ .node polygon,#chatgpt-mermaid-_r_p9_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_p9_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_p9_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_p9_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_p9_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_p9_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}CPP：完整 EPC 96 bitHPP：使用哈希临时编号提前计算并跳过冲突和空闲编号EHPP：划分小规模标签集合TPP：利用前缀树消除重复传输平均约 9 bit平均约 3 bit

注意，TPP 是直接在哈希轮询思想上进行树结构优化，并不要求先执行 EHPP 的分组机制。

# **5. 核心 Idea 与 Intuition**

本文包含三个层次的优化，每一个层次解决不同的问题。

|协议|优化对象|核心思想|
|---|---|---|
|HPP|EPC 长度|哈希生成短编号|
|EHPP|编号随规模增长|分组控制编号长度|
|TPP|编号重复信息|保留公共前缀，只传输变化的后缀|

其中，TPP 是整篇文章最值得关注的部分。

它实际上将一个 RFID 通信问题转化为了两个数学问题：

- 如何通过概率模型最大化有效哈希编号的比例？
    
- 如何通过树结构最小化这些编号的总编码长度？
    

更深层次的思想是利用 Reader 和 Tag 已经共享的信息，减少无线信道中需要重复传输的信息。

# **6. 具体方法与完整实例**

## **6.1 HPP：Hash Polling Protocol**

对应论文 Section III-A 至 III-C。

假设当前存在 8 个尚未读取的标签。

Reader 首先计算编号长度：


$$
h=\lceil\log_2 8\rceil=3
$$

然后向所有标签广播参数：


$$
\langle h,r\rangle
$$

每个标签独立计算：


$$
I_j=H(r,\mathrm{ID}_j)\bmod 2^h
$$

假设得到以下结果：

|标签|哈希编号|
|---|---|
|A|000|
|B|001|
|C|001|
|D|011|
|E|100|
|F|100|
|G|110|
|H|111|

Reader 在本地计算出每一个编号对应的标签数量。

|编号|标签数量|类型|是否轮询|
|---|---|---|---|
|000|1|Singleton|是|
|001|2|Collision|否|
|010|0|Empty|否|
|011|1|Singleton|是|
|100|2|Collision|否|
|101|0|Empty|否|
|110|1|Singleton|是|
|111|1|Singleton|是|

### **第一轮**

Reader 依次广播：

```
000 → A 回复
011 → D 回复
110 → G 回复
111 → H 回复
```

已经完成回复的 A、D、G、H 进入休眠或静默状态。

剩余标签：


$$
\mathcal{T}_2=\{B,C,E,F\}
$$

### **第二轮**

由于只剩下四个标签，Reader 更新参数：


$$
h=\lceil\log_2 4\rceil=2
$$

同时更换随机种子：


$$
r_2\ne r_1
$$

剩余标签重新计算哈希值。

假设此次结果为：

|标签|新编号|
|---|---|
|B|00|
|C|01|
|E|10|
|F|11|

Reader 依次广播这四个编号，所有标签完成信息传输。

整个过程中，轮询向量共使用：


$$
B_{\mathrm{HPP}} =4\times3+4\times2 =20\ \text{bit}
$$

平均每个标签：


$$
w_{\mathrm{HPP}}=\frac{20}{8}=2.5\ \text{bit}
$$

传统 CPP 则需要：


$$
B_{\mathrm{CPP}}=8\times96=768\ \text{bit}
$$

这里是为了说明机制而构造的哈希结果，尚未计入初始化命令、随机种子和响应等待时间。

## **6.2 EHPP：Enhanced Hash Polling Protocol**

对应论文 Section III-D。

HPP 的问题是，当标签数量较大时，临时编号长度依旧会增长。

假设有 100000 个标签。

直接使用 HPP 时，第一轮需要：


$$
h=\lceil\log_2 100000\rceil=17
$$

如果将标签分成大小约为 100 的集合，则每组只需要：


$$
h=\lceil\log_2 100\rceil=7
$$

但是分组本身也存在通信开销。

### **如何实现分组？**

作者考虑过 EPC Gen2 中的 Select 命令。

例如，通过 EPC 的前几位进行筛选。但是，这种方式无法保证在任意 EPC 分布下筛选出指定数量的标签。

因此，作者再次使用哈希函数。

Reader 广播：


$$
\langle f,F,r\rangle
$$

每个标签计算：


$$
I_j=H(r,\mathrm{ID}_j)\bmod F
$$

根据哈希结果是否满足阈值条件，决定是否参与本次分组轮询。

在均匀哈希和论文采用的概率近似下，参与轮询的概率为：


$$
p\approx\frac{f}{F}
$$

因此，期望参与的标签数量为：


$$
\mathbb{E}[N_{\mathrm{active}}] \approx n\frac{f}{F}
$$

例如：


$$
n=100000,\qquad F=1000,\qquad f=1
$$

预期参与标签数量约为：


$$
\mathbb{E}[N_{\mathrm{active}}]\approx100
$$

严格实现时，需要统一取模范围与阈值是否包含端点，避免产生一个编号的偏差。

由于 Reader 已经知道所有 EPC，它也可以提前计算具体哪些标签会参与。

论文将完成一个子集的轮询过程称为一个 Circle。每个 Circle 内部执行完整的 HPP。

Figure 5 显示，在固定 Circle 命令长度的情况下，EHPP 的平均轮询向量基本不随标签总数增长。

Liu-2016-Fast RFID Polling(1).pdf

## **6.3 TPP：Tree-based Polling Protocol**

对应论文 Section IV，也是全文最重要的方法。

下面直接使用论文 Figure 6 和 Figure 7 中的例子。

假设本轮筛选出五个 Singleton Index：

|标签|编号|
|---|---|
|A|000|
|B|010|
|C|011|
|D|101|
|E|111|

### **Step 1：构建二叉前缀树**

左子节点表示 0，右子节点表示 1。

#chatgpt-mermaid-_r_qk_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_qk_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_qk_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_qk_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_qk_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_qk_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_qk_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_qk_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_qk_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_qk_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_qk_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_qk_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_qk_ p{margin:0;}#chatgpt-mermaid-_r_qk_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_qk_ .label text,#chatgpt-mermaid-_r_qk_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .node rect,#chatgpt-mermaid-_r_qk_ .node circle,#chatgpt-mermaid-_r_qk_ .node ellipse,#chatgpt-mermaid-_r_qk_ .node polygon,#chatgpt-mermaid-_r_qk_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .rough-node .label text,#chatgpt-mermaid-_r_qk_ .node .label text,#chatgpt-mermaid-_r_qk_ .image-shape .label,#chatgpt-mermaid-_r_qk_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_qk_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .rough-node .label,#chatgpt-mermaid-_r_qk_ .node .label,#chatgpt-mermaid-_r_qk_ .image-shape .label,#chatgpt-mermaid-_r_qk_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_qk_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_qk_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_qk_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_qk_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_qk_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_qk_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_qk_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_qk_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_qk_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_qk_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_qk_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_qk_ .icon-shape,#chatgpt-mermaid-_r_qk_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_qk_ .icon-shape p,#chatgpt-mermaid-_r_qk_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_qk_ .icon-shape .label rect,#chatgpt-mermaid-_r_qk_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_qk_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_qk_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_qk_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_qk_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_qk_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_qk_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_qk_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_qk_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_qk_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .node rect,#chatgpt-mermaid-_r_qk_ .node circle,#chatgpt-mermaid-_r_qk_ .node ellipse,#chatgpt-mermaid-_r_qk_ .node polygon,#chatgpt-mermaid-_r_qk_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_qk_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_qk_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_qk_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_qk_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Root0101010 · A0 · B1 · C1 · D1 · E

从根节点到每个叶节点的路径构成完整的哈希编号。

例如，标签 B 的路径对应：


$$
010
$$

标签 C 的路径对应：


$$
011
$$

两者共享前缀 01。

### **Step 2：所有标签保存一个状态数组**

每个标签除了保存自己的哈希编号 $I_j$，还保存一个长度为 $h$ 的数组 $A$。

这两个变量的含义不同。

|变量|含义|是否变化|
|---|---|---|
|$I_j$|标签自身的哈希编号|本轮固定|
|$A$|Reader 当前正在指定的编号|每次轮询更新|

每个标签判断：


$$
I_j=A
$$

如果相等，就进行回复。

### **Step 3：按照先序遍历广播变化的后缀**

这是 TPP 的核心操作。

|轮询次数|Reader 发送|保留前缀|更新后的数组 $A$|回复标签|
|---|---|---|---|---|
|1|000|无|000|A|
|2|10|0|010|B|
|3|1|01|011|C|
|4|101|无|101|D|
|5|11|1|111|E|

例如，在第二次轮询之后：


$$
A=010
$$

第三次 Reader 只发送一个 bit：


$$
1
$$

标签将数组 $A$ 的最后一位更新为 1：


$$
010\longrightarrow011
$$

于是标签 C 发现自己的编号与数组一致，进行回复。

全部轮询完成后，HPP 所需发送：


$$
B_{\mathrm{HPP}}=5\times3=15
$$

而 TPP 所需发送：


$$
B_{\mathrm{TPP}}=3+2+1+3+2=11
$$

平均每个标签：


$$
w_{\mathrm{TPP}}=\frac{11}{5}=2.2
$$

这就是论文 Figure 7 的完整执行过程。

Liu-2016-Fast RFID Polling(1).pdf

### **为什么不需要告诉标签要修改哪一位？**

因为 Reader 发送的是整个变化后缀。

若此次接收到的后缀长度为 $k$，标签就替换数组最后 $k$ 个 bit。

例如，旧状态为：

```
010101
```

收到新的后缀：

```
110
```

则新的状态为：

```
010110
```

只要通信协议能够正确识别后缀长度，就不需要额外发送具体的修改位置。

但在真实硬件中，如何低成本地识别消息边界及后缀长度，是论文算法落地时还需要处理的问题。

# **7. 数学公式与理论推导**

这一部分是整篇论文的数学核心，尤其值得精读。

## **7.1 HPP：单例编号的概率**

考虑第 $i$ 轮轮询。

定义：

|符号|含义|
|---|---|
|$n_i$|当前尚未读取的标签数量|
|$h_i$|哈希编号长度|
|$f_i$|可用编号数量|
|$p_i$|某个编号恰好被一个标签选择的概率|
|$n_{s,i}$|单例编号数量的期望|

其中：


$$
f_i=2^{h_i}
$$

HPP 设置：


$$
2^{h_i-1}<n_i\leq2^{h_i}
$$

即：


$$
h_i=\lceil\log_2 n_i\rceil
$$

### **推导 Singleton 概率**

在理想均匀独立哈希假设下，一个标签选择某个特定编号的概率为：


$$
p=\frac{1}{f_i}
$$

定义随机变量 $X$ 为选择该编号的标签数量，则：


$$
X\sim\operatorname{Binomial} \left(n_i,\frac{1}{f_i}\right)
$$

我们需要的是：


$$
P(X=1)
$$

根据二项分布：


$$
p_i= \binom{n_i}{1} \frac{1}{f_i} \left(1-\frac{1}{f_i}\right)^{n_i-1}
$$

因此：


$$
\boxed{ p_i= \frac{n_i}{f_i} \left(1-\frac{1}{f_i}\right)^{n_i-1} }
$$

利用指数函数近似：


$$
\left(1-\frac{1}{f_i}\right)^{n_i-1} \approx e^{-\frac{n_i-1}{f_i}}
$$

得到论文公式（1）：


$$
\boxed{ p_i\approx \frac{n_i}{f_i} e^{-\frac{n_i-1}{f_i}} }
$$

### **单例编号的期望数量**

由于共有 $f_i$ 个编号，根据期望的线性性质：


$$
n_{s,i}=f_i p_i
$$

代入：


$$
\boxed{ n_{s,i}\approx n_i e^{-\frac{n_i-1}{f_i}} }
$$

这就是论文公式（2）。

注意，每个 Singleton Index 恰好对应一个标签，因此单例编号数量也是本轮能够成功轮询的标签数量。

## **7.2 为什么每轮能够读取约 36.8% 至 60.7% 的标签？**

定义负载率：


$$
\lambda_i=\frac{n_i}{f_i}
$$

由于：


$$
\frac{f_i}{2}<n_i\leq f_i
$$

所以：


$$
\frac12<\lambda_i\leq1
$$

在大规模标签近似下，本轮成功读取标签的比例为：


$$
\frac{n_{s,i}}{n_i} \approx e^{-\lambda_i}
$$

当：


$$
\lambda_i=1
$$

成功读取比例约为：


$$
e^{-1}\approx0.3679
$$

即 36.8%。

当负载率趋近于：


$$
\lambda_i=\frac12
$$

成功读取比例趋近于：


$$
e^{-1/2}\approx0.6065
$$

即 60.7%。

因此，论文得到：


$$
\boxed{ 36.8\%\lesssim \frac{n_{s,i}}{n_i} \lesssim60.7\% }
$$

这是基于概率模型的近似比例，并不意味着每一次实际哈希都必然达到该范围。

## **7.3 HPP 需要多少轮？**

第一轮成功读取部分标签，剩余数量的期望近似为：


$$
n_{i+1} \approx n_i-n_{s,i}
$$

即：


$$
\boxed{ n_{i+1}\approx n_i\left( 1-e^{-\frac{n_i-1}{f_i}} \right) }
$$

这是论文公式（3）。

如果为了便于理解，假设每轮成功读取 40% 的标签，则：


$$
n_{i+1}\approx0.6n_i
$$

进一步得到：


$$
n_i\approx0.6^{i-1}n
$$

以 10000 个标签为例：

|已完成轮数|预期剩余标签|
|---|---|
|0|10000|
|1|6000|
|2|3600|
|3|2160|
|4|1296|
|5|778|
|10|60|
|15|5|
|20|少于 1|

因此，在这种几何衰减模型下，所需轮数具有对数级增长特征：


$$
R=O(\log n)
$$

这里是期望衰减模型的数量级分析，而不是实际随机协议的确定性最坏轮数保证。

## **7.4 HPP 的平均轮询向量**

第 $i$ 轮成功轮询 $n_{s,i}$ 个标签，每个编号长度为 $h_i$。

因此，本轮广播的轮询向量总长度为：


$$
B_i=h_i n_{s,i}
$$

所有轮次相加：


$$
B_{\mathrm{HPP}} =\sum_{i=1}^{R}h_i n_{s,i}
$$

所以平均轮询向量为：


$$
\boxed{ w_{\mathrm{HPP}} =\frac{1}{n} \sum_{i=1}^{R}h_i n_{s,i} }
$$

由于标签数量不断减少：


$$
h_i\leq\lceil\log_2 n\rceil
$$

所以：


$$
\boxed{ w_{\mathrm{HPP}} \leq\lceil\log_2 n\rceil }
$$

这对应论文公式（4）和（5）。

Figure 3 显示，标签数量从 1000 增加至 100000 时，HPP 的平均轮询向量从约 10 bit 增加至约 16 bit。

Liu-2016-Fast RFID Polling(1).pdf

## **7.5 EHPP：最优分组规模如何确定？**

这是论文 Theorem 1 的内容。

假设：

- 每组标签数量为 $s$，对应原文的 $n'$。
    
- 初始化一个 Circle 的命令长度为 $l_c$。
    
- 使用 HPP 轮询该组标签需要的总比特数为 $B(s)$。
    

则该组平均每个标签的通信开销为：


$$
w(s)=\frac{B(s)+l_c}{s}
$$

即：


$$
w(s)=\frac{B(s)}{s}+\frac{l_c}{s}
$$

第一项代表 HPP 的轮询开销，第二项代表分组初始化开销。

如果分组太大，HPP 编号就会变长。

如果分组太小，初始化开销就会变大。

因此，这里存在一个典型的优化问题。

论文使用如下近似模型：


$$
\frac{B(s)}{s} =\alpha\log_2s
$$

其中：


$$
\frac1e\leq\alpha\leq1
$$

于是：


$$
w(s)=\alpha\log_2s+\frac{l_c}{s}
$$

将对数换成自然对数：


$$
w(s)=\alpha\frac{\ln s}{\ln2} +\frac{l_c}{s}
$$

对 $s$ 求导：


$$
\frac{\mathrm{d}w}{\mathrm{d}s} = \frac{\alpha}{s\ln2} -\frac{l_c}{s^2}
$$

令导数等于零：


$$
\frac{\alpha}{s\ln2} =\frac{l_c}{s^2}
$$

解得：


$$
\boxed{ s^*=\frac{l_c\ln2}{\alpha} }
$$

由于：


$$
\frac1e\leq\alpha\leq1
$$

得到论文 Theorem 1：


$$
\boxed{ l_c\ln2\leq s^*\leq e l_c\ln2 }
$$

### **具体例子**

假设初始化命令长度为：


$$
l_c=200
$$

那么分组规模的搜索范围为：


$$
s_{\min}=200\ln2\approx138.6
$$


$$
s_{\max}=200e\ln2\approx376.8
$$

所以可以在约 139 至 377 个标签的范围内进行数值搜索。

Figure 4 展示了初始化命令长度与最优分组规模的关系。初始化命令越长，最优分组越大。

这一结论的直觉非常清楚：既然每次初始化成本较高，就应该让每次初始化服务更多标签。

需要注意，论文求导时将 $\alpha$ 作为常数处理，但实际 HPP 开销与分组规模的关系并不一定严格满足这一假设。因此，这个区间更适合作为论文近似模型下的参数搜索依据，而不是对任意实际哈希分布都严格成立的最优性保证。

## **7.6 TPP：为什么可以将轮询长度降低至常数？**

这是全文最重要的数学问题。

首先考虑一个极端情况。

假设哈希编号长度为 $h$，并且所有可能编号都恰好对应一个标签。

那么标签数量为：


$$
n=2^h
$$

对应的前缀树是一棵满二叉树。

#chatgpt-mermaid-_r_re_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_re_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_re_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_re_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_re_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_re_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_re_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_re_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_re_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_re_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_re_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_re_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_re_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_re_ p{margin:0;}#chatgpt-mermaid-_r_re_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_re_ .label text,#chatgpt-mermaid-_r_re_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .node rect,#chatgpt-mermaid-_r_re_ .node circle,#chatgpt-mermaid-_r_re_ .node ellipse,#chatgpt-mermaid-_r_re_ .node polygon,#chatgpt-mermaid-_r_re_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_re_ .rough-node .label text,#chatgpt-mermaid-_r_re_ .node .label text,#chatgpt-mermaid-_r_re_ .image-shape .label,#chatgpt-mermaid-_r_re_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_re_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_re_ .rough-node .label,#chatgpt-mermaid-_r_re_ .node .label,#chatgpt-mermaid-_r_re_ .image-shape .label,#chatgpt-mermaid-_r_re_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_re_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_re_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_re_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_re_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_re_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_re_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_re_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_re_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_re_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_re_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_re_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_re_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_re_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_re_ .icon-shape,#chatgpt-mermaid-_r_re_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_re_ .icon-shape p,#chatgpt-mermaid-_r_re_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_re_ .icon-shape .label rect,#chatgpt-mermaid-_r_re_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_re_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_re_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_re_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_re_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_re_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_re_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_re_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_re_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_re_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_re_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_re_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_re_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_re_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_re_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_re_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_re_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_re_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_re_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_re_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_re_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_re_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_re_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_re_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_re_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_re_ .node rect,#chatgpt-mermaid-_r_re_ .node circle,#chatgpt-mermaid-_r_re_ .node ellipse,#chatgpt-mermaid-_r_re_ .node polygon,#chatgpt-mermaid-_r_re_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_re_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_re_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_re_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_re_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_re_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Root010101000001010011100101110111

如果使用 HPP，必须发送：


$$
B_{\mathrm{HPP}}=h2^h
$$

而使用 TPP，每一个非根节点只需要广播一次。

第一层有 2 个节点，第二层有 4 个节点，第 $h$ 层有 $2^h$ 个节点。

因此：


$$
B_{\mathrm{TPP}}=\sum_{j=1}^{h}2^j
$$

根据等比数列求和：


$$
B_{\mathrm{TPP}}=2^{h+1}-2
$$

平均每个标签：


$$
w_{\mathrm{TPP}} =\frac{2^{h+1}-2}{2^h}
$$

即：


$$
\boxed{ w_{\mathrm{TPP}}=2-\frac{2}{2^h} }
$$

当标签数量越来越多：


$$
\lim_{h\to\infty}w_{\mathrm{TPP}}=2
$$

**这就是 TPP 能够将平均轮询向量从对数级降低至常数级的根本原因。**

随着标签数量增加，虽然单个编号的长度增长了，但是不同标签之间共享的公共前缀也增加了。

不过，实际哈希不可能保证每个编号都恰好对应一个标签，因此前缀树不是满二叉树。下面就需要分析一般情况下的理论上界。

## **7.7 TPP：一般情况下的树节点数量上界**

假设第 $i$ 轮：

- 树的高度为 $h_i$。
    
- Singleton Index 数量为 $m_i$。
    
- 除根节点外的树节点数量为 $L_i$。
    

平均轮询向量为：


$$
w_i=\frac{L_i}{m_i}
$$

对于固定的叶节点数量，什么情况下树节点数量最多？

答案是：尽可能早地分叉。

例如，以下两种树结构都包含两个叶节点。

#chatgpt-mermaid-_r_rl_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_rl_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_rl_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_rl_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_rl_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_rl_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_rl_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_rl_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_rl_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_rl_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_rl_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_rl_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_rl_ p{margin:0;}#chatgpt-mermaid-_r_rl_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_rl_ .label text,#chatgpt-mermaid-_r_rl_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .node rect,#chatgpt-mermaid-_r_rl_ .node circle,#chatgpt-mermaid-_r_rl_ .node ellipse,#chatgpt-mermaid-_r_rl_ .node polygon,#chatgpt-mermaid-_r_rl_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .rough-node .label text,#chatgpt-mermaid-_r_rl_ .node .label text,#chatgpt-mermaid-_r_rl_ .image-shape .label,#chatgpt-mermaid-_r_rl_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_rl_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .rough-node .label,#chatgpt-mermaid-_r_rl_ .node .label,#chatgpt-mermaid-_r_rl_ .image-shape .label,#chatgpt-mermaid-_r_rl_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_rl_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_rl_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_rl_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_rl_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_rl_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_rl_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_rl_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_rl_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_rl_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_rl_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_rl_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_rl_ .icon-shape,#chatgpt-mermaid-_r_rl_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_rl_ .icon-shape p,#chatgpt-mermaid-_r_rl_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_rl_ .icon-shape .label rect,#chatgpt-mermaid-_r_rl_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_rl_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_rl_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_rl_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_rl_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_rl_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_rl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_rl_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_rl_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_rl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_rl_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_rl_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_rl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_rl_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_rl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_rl_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_rl_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_rl_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_rl_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_rl_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .node rect,#chatgpt-mermaid-_r_rl_ .node circle,#chatgpt-mermaid-_r_rl_ .node ellipse,#chatgpt-mermaid-_r_rl_ .node polygon,#chatgpt-mermaid-_r_rl_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_rl_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_rl_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_rl_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_rl_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_rl_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}共享前缀较少共享前缀较多Root0101000111Root00000001

左边只需要发送 4 bit，右边需要发送 6 bit。

假设整数 $k$ 满足：


$$
2^k<m_i\leq2^{k+1}
$$

那么前 $k$ 层最多具有完整二叉树的节点数。

后面的每一层最多具有 $m_i$ 个节点。

因此：


$$
L_i\leq \sum_{j=1}^{k}2^j+(h_i-k)m_i
$$

求和得到论文公式（7）：


$$
\boxed{ L_i^+=2^{k+1}-2+(h_i-k)m_i }
$$

除以叶节点数量：


$$
\boxed{ w_i^+ =\frac{2^{k+1}-2}{m_i}+h_i-k }
$$

这就是论文公式（8）。

接下来需要考虑如何让这个上界尽可能小。

## **7.8 如何选择最优哈希编号长度？**

定义：


$$
\mu=\frac{m_i}{2^{h_i}}
$$

这里的 $\mu$ 表示所有可能编号中 Singleton Index 所占的比例。

注意区别两个非常容易混淆的概率。

|指标|含义|近似表达式|
|---|---|---|
|标签成功比例|一个标签能够被成功轮询的概率|$e^{-\lambda}$|
|单例编号比例|一个编号恰好对应一个标签的概率|$\lambda e^{-\lambda}$|

其中负载率为：


$$
\lambda=\frac{n_i}{2^{h_i}}
$$

根据前面 HPP 的概率推导：


$$
m_i\approx n_i e^{-\frac{n_i}{2^{h_i}}}
$$

因此：


$$
\boxed{ \mu=\lambda e^{-\lambda} }
$$

论文 Theorem 2 表明，在编号长度固定时，单例编号密度越高，平均轮询向量的上界就越小。

所以优化目标变为：


$$
\max_\lambda\ \lambda e^{-\lambda}
$$

对其求导：


$$
\frac{\mathrm{d}\mu}{\mathrm{d}\lambda} =e^{-\lambda}(1-\lambda)
$$

令导数等于零：


$$
1-\lambda=0
$$

得到：


$$
\lambda^*=1
$$

此时：


$$
\boxed{ \mu_{\max}=\frac1e\approx0.3679 }
$$

这也就是论文 Figure 8 中曲线的峰值。

直觉上：

- 如果编号空间太小，标签之间容易发生哈希冲突。
    
- 如果编号空间太大，很多编号处于空闲状态，前缀树不够紧凑。
    
- 因此，TPP 希望标签数量与编号空间大小接近。
    

## **7.9 为什么会出现自然对数** $\ln2$**？**

由于编号长度 $h_i$ 必须为整数，编号空间只能是：


$$
1,2,4,8,16,32,\ldots
$$

并不能随意设定编号空间大小。

例如，当存在 700 个标签时，编号空间可以选择 512 或 1024，但不能直接选择 700。

假设两个相邻可选编号长度对应的负载率分别为：


$$
\lambda_1
$$

和：


$$
\lambda_2=2\lambda_1
$$

在最不利的临界情况下，两种选择具有相同的单例编号比例：


$$
\mu(\lambda_1)=\mu(2\lambda_1)
$$

代入概率表达式：


$$
\lambda_1e^{-\lambda_1} =2\lambda_1e^{-2\lambda_1}
$$

约去 $\lambda_1$：


$$
e^{-\lambda_1}=2e^{-2\lambda_1}
$$

整理得到：


$$
e^{\lambda_1}=2
$$

所以：


$$
\boxed{\lambda_1=\ln2}
$$

因此，选择合适的整数编号长度后，可以将负载率控制在：


$$
\boxed{ \ln2\leq\frac{n_i}{2^{h_i}}<2\ln2 }
$$

即：


$$
0.6931\leq\lambda<1.3863
$$

对应最优编号长度：


$$
\boxed{ h_i= \left\lfloor \log_2\frac{n_i}{\ln2} \right\rfloor }
$$

这里原文公式（13）的指数符号存在明显的排版错误，应当结合公式（12）使用负指数，才能得到后续的 $\ln2$ 结论。以上推导采用修正后的表达式。

## **7.10 最重要的结论：3.44 bit 是如何推导出来的？**

将临界负载率代入单例编号比例：


$$
\mu_{\min} =\ln2\cdot e^{-\ln2}
$$

由于：


$$
e^{-\ln2}=\frac12
$$

因此：


$$
\boxed{ \mu_{\min}=\frac{\ln2}{2}\approx0.3466 }
$$

这意味着在论文的近似概率模型下，通过合理选择哈希编号长度，即使遇到最不利的整数取值情况，仍然能够使单例编号的期望密度达到约 34.66%。

又因为：


$$
m_i=\mu 2^{h_i}
$$

而：


$$
0.25<0.3466<0.5
$$

因此：


$$
2^{h_i-2}<m_i\leq2^{h_i-1}
$$

所以，前面公式中的 $k$ 可以取为：


$$
k=h_i-2
$$

代入树节点数量上界：


$$
w_i^+ = \frac{2^{k+1}-2}{m_i}+h_i-k
$$

得到：


$$
w_i^+ = \frac{2^{h_i-1}-2} {\mu2^{h_i}}+2
$$

忽略分子中的负项，可以进一步得到：


$$
w_i^+ < \frac{2^{h_i-1}} {\mu2^{h_i}}+2
$$

即：


$$
w_i^+< \frac{1}{2\mu}+2
$$

代入：


$$
\mu_{\min}=\frac{\ln2}{2}
$$

最终得到：


$$
w_i^+< \frac1{\ln2}+2
$$

所以：


$$
\boxed{ w_i^+<3.4427 }
$$

这就是论文公式（16）所给出的著名结论：


$$
\boxed{ w_{\mathrm{TPP}}\lesssim3.44\ \text{bit} }
$$

相比传统 CPP：


$$
\frac{96}{3.44}\approx27.91
$$

平均轮询向量理论上缩短约 28 倍。

Liu-2016-Fast RFID Polling(1).pdf

需要特别注意，这是论文基于均匀哈希、期望单例数量和指数近似得到的理论结果，而不是对每一次随机哈希实现的确定性最坏情况保证。

## **7.11 从算法复杂度角度理解本文贡献**

忽略初始化命令和固定协议开销，仅考虑轮询向量总长度：

|方法|平均每标签开销|总通信开销|
|---|---|---|
|CPP|96 bit|$96n$|
|HPP|$O(\log n)$|$O(n\log n)$|
|EHPP|常数|$O(n)$|
|TPP|约 3 bit|$O(n)$|

CPP 本身也是线性复杂度，所以不能简单地说 TPP 将 CPP 的算法复杂度从对数级降低到线性级。

准确的说法是：

**TPP 将 HPP 的轮询向量开销从对数级降低至常数级，同时大幅降低了相对于 CPP 的线性通信成本系数。**

# **8. 系统架构、硬件配置及实现细节**

## **8.1 系统架构**

#chatgpt-mermaid-_r_s2_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_s2_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_s2_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_s2_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_s2_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_s2_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_s2_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_s2_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_s2_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_s2_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_s2_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_s2_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_s2_ p{margin:0;}#chatgpt-mermaid-_r_s2_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_s2_ .label text,#chatgpt-mermaid-_r_s2_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .node rect,#chatgpt-mermaid-_r_s2_ .node circle,#chatgpt-mermaid-_r_s2_ .node ellipse,#chatgpt-mermaid-_r_s2_ .node polygon,#chatgpt-mermaid-_r_s2_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .rough-node .label text,#chatgpt-mermaid-_r_s2_ .node .label text,#chatgpt-mermaid-_r_s2_ .image-shape .label,#chatgpt-mermaid-_r_s2_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_s2_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .rough-node .label,#chatgpt-mermaid-_r_s2_ .node .label,#chatgpt-mermaid-_r_s2_ .image-shape .label,#chatgpt-mermaid-_r_s2_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_s2_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_s2_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_s2_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_s2_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_s2_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_s2_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_s2_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_s2_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_s2_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_s2_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_s2_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_s2_ .icon-shape,#chatgpt-mermaid-_r_s2_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_s2_ .icon-shape p,#chatgpt-mermaid-_r_s2_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_s2_ .icon-shape .label rect,#chatgpt-mermaid-_r_s2_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_s2_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_s2_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_s2_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_s2_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_s2_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_s2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_s2_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_s2_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_s2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_s2_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_s2_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_s2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_s2_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_s2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_s2_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_s2_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_s2_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_s2_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_s2_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .node rect,#chatgpt-mermaid-_r_s2_ .node circle,#chatgpt-mermaid-_r_s2_ .node ellipse,#chatgpt-mermaid-_r_s2_ .node polygon,#chatgpt-mermaid-_r_s2_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_s2_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_s2_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_s2_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_s2_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_s2_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Backend Server：存储所有EPCReader计算所有标签的 Hash Index筛选 Singleton Index构建 Binary Polling Tree依次广播差分后缀Tag ATag BTag C采集标签信息

Reader 侧主要负责复杂计算，包括哈希、冲突预测、参数优化以及树结构构建。

Tag 侧只需要完成相对简单的操作：

- 根据种子及自身 EPC 计算哈希值。
    
- 保存自身哈希编号。
    
- 保存当前轮询状态数组。
    
- 更新状态数组的后缀。
    
- 比较两个编号是否相等。
    
- 回复数据或者进入静默状态。
    

这一设计体现了 RFID 系统中的一个重要原则，即尽量将复杂计算放在计算资源更加充足的 Reader 或 Backend Server 上。

## **8.2 能否直接使用你目前的 Impinj Reader 实现？**

结合你目前已经完成的 EPC、TID、RSSI、Phase 和 Doppler 读取实验，需要区分两个层次。

|功能|普通 Impinj + LLRP|
|---|---|
|获取所有 EPC|可以|
|在 Java 中计算哈希值|可以|
|筛选 Singleton Index|可以|
|构建二叉前缀树|可以|
|仿真整个轮询算法|可以|
|让普通标签计算指定哈希函数|标准命令不直接支持|
|让普通标签保存并更新 TPP 数组|标准命令不直接支持|
|广播自定义后缀轮询命令|需要额外的底层协议支持|

因此，你可以直接在 IntelliJ IDEA 中使用 Java 复现论文的算法和仿真结果。

但是，仅使用普通 Impinj Reader、商用无源 RFID 标签以及标准 LLRP 接口，通常不能完整实现本文提出的空中接口协议。

论文遵循 C1G2 的通信速率与时间参数进行仿真，并不等同于该协议可以直接部署在未经修改的 C1G2 标签上。

这是阅读这类 RFID 协议论文时需要特别关注的区别。

# **9. 实验设计与结果分析**

## **9.1 实验配置**

论文使用 Java 进行仿真，每项结果取 100 次仿真的平均值。

|参数|数值|
|---|---|
|Reader 发送速率|26.7 kbps|
|Tag 发送速率|40 kbps|
|Reader 每 bit 耗时|37.45 μs|
|Tag 每 bit 耗时|25 μs|
|Reader 发送后等待时间 $T_1$|100 μs|
|Tag 回复后等待时间 $T_2$|50 μs|
|EHPP Circle 命令|128 bit|
|EHPP 内部 HPP 初始化命令|32 bit|
|仿真次数|100 次|

这些参数来自论文 Section V-A 和 V-B。

Liu-2016-Fast RFID Polling(1).pdf

## **9.2 Figure 10：平均轮询向量对比**

论文第九页的 Figure 10 是最核心的实验图之一。

|协议|平均轮询向量|
|---|---|
|CPP|96 bit|
|Coded Polling|48 bit|
|HPP|约 9.5–16 bit|
|EHPP|约 9 bit|
|TPP|约 3.06 bit|

其中，Coded Polling 和 CPP 的数值属于论文中的基准说明，并未全部绘制在 Figure 10 上。

TPP 实际仿真结果约为：


$$
w_{\mathrm{sim}}=3.06
$$

理论上界近似为：


$$
w_{\mathrm{bound}}=3.44
$$

Figure 9 根据理论上界公式计算得到的数值则约为 3.38 bit。

因此，可以区分三个数值：

|数值|含义|
|---|---|
|3.44 bit|统一理论上界近似值|
|3.38 bit|根据理论模型进行数值计算的结果|
|3.06 bit|Java 随机仿真的实际平均结果|

实际仿真小于理论计算值，是因为实际生成的前缀树通常不会每次都呈现节点最多的最不利结构。

## **9.3 如何计算整个轮询时间？**

定义：

- $w$ 为平均轮询向量长度。
    
- $\ell$ 为标签返回的数据长度。
    

论文采用的单次轮询时间模型为：


$$
T= 37.45(4+w) +T_1+25\ell+T_2
$$

代入时间参数：


$$
\boxed{ T=299.8+37.45w+25\ell }
$$

单位为微秒。

其中 4 bit 是论文采用的 QueryRep 命令开销。

例如，使用 TPP 读取 1 bit 信息：


$$
w=3.06,\qquad\ell=1
$$

因此：


$$
T=299.8+37.45\times3.06+25
$$


$$
T\approx439.4\ \mu s
$$

如果存在 10000 个标签：


$$
T_{\mathrm{total}} \approx10000\times439.4\ \mu s
$$

即：


$$
T_{\mathrm{total}}\approx4.39\ s
$$

这与论文 Table I 的结果基本一致。

## **9.4 Table I–III：信息采集时间对比**

以 10000 个标签为例，论文实验结果如下：

|协议|1 bit 信息|16 bit 信息|32 bit 信息|
|---|---|---|---|
|CPP|37.70 s|41.45 s|45.45 s|
|HPP|8.12 s|11.87 s|15.89 s|
|EHPP|6.63 s|10.39 s|14.39 s|
|MIC|5.15 s|9.50 s|14.15 s|
|**TPP**|**4.39 s**|**8.14 s**|**12.14 s**|
|理论时间下界|3.24 s|6.99 s|10.99 s|

采集 10000 个标签的 1 bit 信息，耗时对比：

|协议|相对耗时|时间|
|---|---|---|
|CPP|████████████████████|37.70 s|
|HPP|████▎|8.12 s|
|EHPP|███▌|6.63 s|
|MIC|██▊|5.15 s|
|TPP|██▎|4.39 s|
|Lower Bound|█▋|3.24 s|

相比此前先进的 MIC：


$$
\frac{5.15-4.39}{5.15} \approx14.76\%
$$

这就是摘要所强调的 14.8% 性能提升。

这里也需要注意，原文正文称 37.70 秒约为 3.24 秒的 10.64 倍，但根据表格重新计算，应为约 11.64 倍，属于正文中的数值错误。

Liu-2016-Fast RFID Polling(1).pdf

## **9.5 为什么轮询向量缩短了 31 倍，总时间却没有缩短 31 倍？**

因为 RFID 通信不仅仅包含轮询向量。

总时间还包括：


$$
T_{\mathrm{total}} = T_{\mathrm{command}} + T_{\mathrm{poll}} + T_{\mathrm{response}} + T_{\mathrm{waiting}}
$$

TPP 主要优化的是：


$$
T_{\mathrm{poll}}
$$

但是其他时间并不会同时缩短。

当标签返回的数据越来越长时，有效数据传输时间在总时间中所占的比例越来越大，优化轮询向量所带来的相对收益自然会下降。

因此，这篇论文的方法尤其适用于：

- Missing Tag Detection。
    
- 大规模标签状态监测。
    
- 少量传感器数据采集。
    
- 对已知标签集合进行频繁轮询。
    

# **10. 方法局限性与可复现性**

## **10.1 必须提前知道所有预期标签的 EPC**

这是本文最重要的限制。

如果 Reader 不知道所有标签的 EPC，就无法提前计算全部哈希编号，也就无法知道哪些编号存在冲突。

假设 Reader 认为：


$$
H(r,\mathrm{ID}_A)=010
$$

并且只有 A 获得这个编号。

但是突然进入一个未知标签 X，恰好满足：


$$
H(r,\mathrm{ID}_X)=010
$$

那么 Reader 广播 010 后，两个标签可能同时回复。

因此，本文的无碰撞性质依赖于已知标签集合和实际参与标签集合之间的一致性。

## **10.2 对哈希函数的要求**

论文的数学推导依赖理想均匀哈希假设。

如果哈希函数分布不均匀，某些编号就会被大量标签选择，实际的 Singleton Index 比例可能低于理论预测。

对于低成本无源标签，哈希函数还必须满足较低的硬件计算和存储开销。

论文没有通过实际芯片实验充分验证这部分成本。

## **10.3 TPP 对通信同步的要求**

假设当前所有标签保存：

```
010
```

Reader 广播：

```
1
```

理论上所有标签应将状态更新为：

```
011
```

但是，某个标签因为信号质量差而没有接收到这个命令，其状态仍为：

```
010
```

之后再接收新的后缀时，它可能无法正确重建当前轮询向量。

因此，实际应用需要考虑同步恢复机制、完整编号重传和错误检测。

这是论文没有充分展开讨论，但实际系统中非常重要的问题。

## **10.4 3.44 bit 并非严格的随机最坏情况上界**

论文将 Singleton Index 的期望数量代入前缀树的节点上界进行推导。

然而，实际 Singleton Index 数量是一个随机变量，可能明显小于期望值。

例如，如果某一轮只有一个 Singleton Index，则 Reader 可能仍需要发送完整的 $h_i$ bit 编号。

因此，不能将 3.44 bit 理解为：

> 无论发生什么，每一轮或每一个标签都绝不会超过 3.44 bit。

更准确的理解是，这是论文在理想哈希和期望数量近似下得到的平均轮询向量上界估计。

## **10.5 缺少真实 RFID 硬件实验**

文章所有主要性能结果均来自 Java 仿真，没有展示实际商用 Reader 与 Tag 构成的完整 TPP 系统。

因此，以下因素仍需要进一步验证：

- 无源标签的计算与供电能力。
    
- RF 信道中的丢包。
    
- 命令帧和 CRC 开销。
    
- 自定义命令的解析。
    
- 标签状态同步。
    
- 实际的端到端采集延迟。
    

论文的算法创新是成立且清晰的，但协议实际部署的可行性并没有通过真实硬件实验得到同等程度的证明。

# **11. 潜在创新点与后续研究方向**

从你后续 RFID 科研的角度来看，这篇文章可以引出几个值得研究的问题。

## **11.1 自适应哈希种子选择**

本文每轮使用随机种子生成哈希编号。

但是 Reader 已经知道全部标签的 EPC，而且计算资源比较充足。

因此，是否可以在广播随机种子之前，先测试多个候选种子，选择产生更紧凑前缀树的种子？

例如：


$$
r^*= \arg\min_{r\in\mathcal{R}} \frac{L(r)}{m(r)}
$$

其中：

- $L(r)$ 表示种子对应的前缀树节点数。
    
- $m(r)$ 表示 Singleton Index 的数量。
    

甚至可以同时优化种子和编号长度：


$$
(r^*,h^*)= \arg\min_{r,h} \frac{L(r,h)}{m(r,h)}
$$

实际还应该考虑每轮成功读取的标签数量和初始化成本，避免出现平均编码很短但每轮只能读取极少标签的情况。

本质上是用 Reader 的计算时间换取更短的无线通信时间。

## **11.2 更精确的前缀树期望模型**

论文采用最坏树结构计算节点数量上界。

实际上，在理想条件下，还可以进一步推导随机前缀树的期望节点数量。

假设从 $2^h$ 个可能编号中均匀选择 $m$ 个不同编号。

对于深度为 $d$ 的某个前缀，该前缀包含：


$$
2^{h-d}
$$

个可能的完整编号。

该前缀没有被任何编号选中的概率为：


$$
P_{\mathrm{empty}} = \frac{ \binom{2^h-2^{h-d}}{m} }{ \binom{2^h}{m} }
$$

因此，第 $d$ 层的期望节点数量为：


$$
\mathbb{E}[L_d] = 2^d \left( 1- \frac{ \binom{2^h-2^{h-d}}{m} }{ \binom{2^h}{m} } \right)
$$

整个前缀树的期望节点数量为：


$$
\boxed{ \mathbb{E}[L] = \sum_{d=1}^{h} 2^d \left( 1- \frac{ \binom{2^h-2^{h-d}}{m} }{ \binom{2^h}{m} } \right) }
$$

平均轮询向量的条件期望就是：


$$
\boxed{ \mathbb{E}[w\mid m] = \frac{\mathbb{E}[L]}{m} }
$$

这段推导是对原文的数学扩展，并非论文已经提出的方法。

它可以用于进一步解释为什么实际仿真结果约为 3.06 bit，而理论上界接近 3.44 bit。

对于你的数学背景，这是一个很适合尝试推导和仿真验证的小问题。

## **11.3 面向不可靠信道的 Robust TPP**

传统 TPP 假设标签始终正确接收 Reader 的每次广播。

可以进一步引入下行丢包概率：


$$
p_e=P(\text{command loss})
$$

然后研究差分编码带来的状态错误传播。

例如，每隔 $K$ 次轮询发送一次完整编号，让所有标签重新同步。

需要优化：


$$
K^*= \arg\min_K \mathbb{E}[T_{\mathrm{total}}(K)]
$$

其中完整编号广播越频繁，额外通信开销越大，但同步错误的风险越低。

这就将原来的通信压缩问题进一步转化为可靠性与通信成本之间的优化问题。

## **11.4 从已知标签集合扩展到动态标签集合**

现实中的 RFID 系统可能存在标签不断进入或离开的情况。

本文的静态集合假设可以扩展为：


$$
\mathcal{T}(t)
$$

即随时间变化的标签集合。

潜在研究问题包括如何检测新标签、更新已有轮询树、处理离开通信区域的标签，以及避免未知标签破坏已经建立的无碰撞轮询顺序。

以上都是基于本文局限性提出的研究设想，尚未进行完整的相关工作检索，不能直接认定为尚无人研究的创新点。

# **12. 推荐后续阅读的相关顶会论文**

以下论文主要来自本文自身的参考文献，按照知识依赖和研究关联性排序，而不是按照发表时间排序。

|优先级|论文|会议|学习重点|
|---|---|---|---|
|1|Energy-efficient Polling Protocols in RFID Systems|MobiHoc 2011|Polling、CRC 编码及通信优化|
|2|Efficient Information Collection Protocols for Sensor-Augmented RFID Networks|INFOCOM 2011|MIC、多哈希机制|
|3|Fast RFID Grouping Protocols|INFOCOM 2015|标签分组、概率算法|
|4|Identifying the Missing Tags in a Large RFID System|MobiHoc 2010|缺失标签识别|
|5|P-MTI: Physical-Layer Missing Tag Identification via Compressive Sensing|INFOCOM 2013|压缩感知与物理层识别|
|6|A Time-Efficient Information Collection Protocol for Large-Scale RFID Systems|INFOCOM 2012|大规模信息采集|

建议优先精读第一、第二和第三篇，因为它们与本文的方法设计直接相关。第五篇则可以帮助你理解如何从纯通信协议研究过渡到数学方法与无线物理层相结合的研究。

Liu-2016-Fast RFID Polling(1).pdf

# **13. 如何复现这篇论文？**

你不需要一开始就连接 Impinj Reader。可以先在 Java 或 Python 中完成完整的算法仿真。

建议采用以下实验顺序：

|阶段|实验内容|验证目标|
|---|---|---|
|1|随机生成 96 bit EPC|模拟已知标签集合|
|2|实现均匀哈希函数|验证哈希编号分布|
|3|统计 Empty、Singleton、Collision|验证概率公式|
|4|实现 HPP 多轮轮询|复现 Figure 3|
|5|实现 EHPP 分组|复现 Figure 4、5|
|6|实现 Trie 和先序遍历|复现 Figure 6、7|
|7|搜索最优哈希编号长度|验证公式（15）|
|8|比较平均轮询向量|复现 Figure 10|
|9|加入通信时间参数|复现 Table I–III|
|10|加入丢包及状态同步机制|尝试扩展研究|

其中，第一阶段至第八阶段完全可以脱离真实 RFID 硬件进行。

# **14. 全文总结**

这篇论文最值得学习的不只是最终将轮询向量降低至 3 bit，而是作者如何逐步寻找系统中的冗余信息，并利用数学和数据结构将其消除。

|研究层次|采用的知识|
|---|---|
|发现通信瓶颈|RFID 通信协议|
|压缩标签身份|哈希函数|
|预测标签碰撞|二项分布、概率论|
|优化分组规模|微积分、参数优化|
|消除公共前缀冗余|Trie、二叉树遍历|
|推导性能上界|组合数学、等比数列|
|优化哈希空间|指数函数、离散优化|
|验证性能|Monte Carlo 仿真|

如果只记住这篇论文的四个数学公式，建议记住：

**第一个：哈希负载率**


$$
\lambda=\frac{n}{2^h}
$$

**第二个：单例编号比例**


$$
\mu=\lambda e^{-\lambda}
$$

**第三个：前缀树平均轮询向量**


$$
w=\frac{L}{m}
$$

**第四个：TPP 的理论上界估计**


$$
w^+\lesssim2+\frac1{\ln2} \approx3.44
$$

这四个公式串联起来，就构成了整篇论文最核心的数学逻辑。

从科研方法上看，本文展示了一种典型的 RFID 算法研究范式：**将实际通信瓶颈抽象为数学问题，利用已有的概率模型和数据结构设计新协议，再通过理论分析与仿真证明其性能优势。** 对于从数学转向 RFID 和计算机系统研究而言，这种研究范式尤其值得掌握。