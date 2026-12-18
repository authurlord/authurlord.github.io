---
permalink: /zh/
title: "个人简介"
excerpt: "晏梦懿，山东大学人工智能学院。研究数据价值度量与大模型后训练、数据智能体、结构化数据问答、数据质量与实体解析、以数据为中心的机器人学习。"
author_profile: true
lang: zh
---

<style>
    :root {
      font-size: 16px;
    }
</style>

**晏梦懿**，[山东大学人工智能学院](https://www.ai.sdu.edu.cn/)助理教授、硕士生导师，[山东大学通用智能实验室](https://gail.sdu.edu.cn/)成员，兼任[山东省人工智能学院](https://www.ai.sdu.edu.cn/info/1088/1520.htm)双聘导师。

2025 年 6 月在[北京航空航天大学计算机学院](https://scse.buaa.edu.cn/)获得博士学位，师从[李建欣教授](https://scse.buaa.edu.cn/info/1546/10597.htm)。2017 年在[北京航空航天大学数学科学学院](https://math.buaa.edu.cn/)获得理学学士学位。博士期间曾在[深圳计算科学研究院](https://en.sics.ac.cn)担任研究实习生。

研究方向为数据管理与机器学习，关注数据质量与数据选择对大模型学习、推理和智能体决策的影响。

<div class="student-intake">
  <strong>2027 级硕士生招生</strong> · 预计招收 <strong>1–2 名</strong>硕士生，最终名额以学院安排为准。欢迎对以下方向感兴趣的同学<a href="mailto:yanmy@sdu.edu.cn">来信交流</a>，简单介绍你想研究的问题或做过的项目。
</div>

# 研究方向
{: #research }

### 数据价值度量与大模型后训练

训练数据的价值取决于目标任务和模型当前的能力。研究重点是将数据归因与大模型后训练相结合，根据模型的学习进程动态选择训练样本、调整数据配比，兼顾新能力的学习与已有能力的保持。

<p class="research-refs" markdown="span"><span>[StructInf](https://doi.org/10.1145/3770855.3817953) (KDD 2026)</span><span>[MELD](https://doi.org/10.1145/3637528.3671873) (KDD 2024)</span><span>MELD-DS (TKDE 已录用)</span></p>

### 数据智能体

研究数据智能体在信息不完备条件下的自主决策，重点关注智能体如何主动获取证据、动态调整分析计划，并建立分析结论与原始数据之间可追溯的联系。

<p class="research-refs" markdown="span"><span>[PASCAL](https://aclanthology.org/2026.emnlp-main.465/) (EMNLP 2026)</span></p>

### 结构化数据问答

面向表格、关系数据库和知识图谱，研究自然语言问题与数据结构之间的语义关联。重点关注检索与推理的协同优化，在提高复杂问答准确性的同时降低计算成本。

<p class="research-refs" markdown="span"><span>[SPARQ](https://doi.org/10.1109/ICDE65706.2026.00199) (ICDE 2026)</span><span>[DynaGraph](https://doi.org/10.1145/3856329) (SIGMOD 2027)</span><span>[RAFL](https://doi.org/10.1007/978-981-97-5779-4_23) (DASFAA 2024)</span></p>

### 数据质量与实体解析

研究多源数据融合中的实体一致性问题，结合实体解析、数据清洗与关系增强，使不同来源的记录在信息缺失或相互冲突的情况下仍能准确、一致地描述同一实体。

<p class="research-refs" markdown="span"><span>[GIDCL](https://doi.org/10.1145/3698811) (SIGMOD 2025)</span><span>[PUER](https://aclanthology.org/2025.findings-emnlp.1336/) (EMNLP 2025 Findings)</span><span>[FUSER](https://doi.org/10.1007/s11704-025-41143-4) (FCS 2025)</span><span>[元组拆分](https://doi.org/10.1145/3626763) (SIGMOD 2024)</span><span>[关系增强](https://doi.org/10.14778/3681954.3681987) (VLDB 2024)</span><span>[UDAEB](/files/Conference/UEADB_BigData.pdf) (IEEE Big Data 2024)</span></p>

### 以数据为中心的机器人学习

面向机械臂操作，探索视觉–语言–动作（VLA）模型的数据规模效应，重点关注示范轨迹的数量、质量与多样性对模型泛化能力的影响。在太空抓取仿真中，研究自由漂浮目标的稳定捕获，以及机械臂与基座耦合运动的物理建模。

<p class="research-refs" markdown="span"><span>[CoMo-WM](https://arxiv.org/abs/2612.14830)（预印本，2026）</span><span>[AstroBench](https://arxiv.org/abs/2611.37278)（预印本，2026）</span></p>

# 最新动态

<ul class="research-news" tabindex="0" aria-label="最新动态">
<li><span>2026 年 12 月</span> 低资源数据预处理论文 MELD-DS 获 <b>IEEE TKDE</b> 录用（Regular Paper）。</li>
<li><span>2026 年 9 月</span> DynaGraph 获 <b>SIGMOD 2027</b> 录用，已于 2026 年 12 月在 PACMMOD 在线发表。 {% assign news_paper = site.publications | where: "paper_key", "dynagraph" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>2026 年 8 月</span> 交互式 Text-to-SQL 论文 PASCAL 获 <b>EMNLP 2026 主会</b>录用。 {% assign news_paper = site.publications | where: "paper_key", "pascal" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>2026 年 5 月</span> 大语言模型影响函数估计论文 StructInf 获 <b>KDD 2026</b> 录用。 {% assign news_paper = site.publications | where: "paper_key", "structinf" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>2026 年 2 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf">SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing</a> 被 <b>ICDE 2026</b> 录用。 </li>
<li><span>2025 年 8 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/PUER_EMNLP_Camera_Ready.pdf">PUER: Boosting Few-shot Positive-Unlabeled Entity Resolution with Reinforcement Learning</a> 获 <b>Findings of EMNLP 2025</b> 录用。 </li>
<li><span>2025 年 7 月</span> 入职<a href="https://www.ai.sdu.edu.cn/">山东大学人工智能学院</a>（SDU），任助理教授。 </li>
<li><span>2025 年 6 月</span> 论文 <a href="https://authurlord.github.io/files/Journal/FUSER_FCS.pdf">Towards Uncertainty-Calibrated Structural Data Enrichment with Large Language Model for Few-Shot Entity Resolution</a> 被 <b>Frontiers of Computer Science, 2025</b> 录用。 </li>
<li><span>2024 年 12 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/UEADB_BigData.pdf">Unsupervised Domain Adaptation for Entity Blocking Leveraging Large Language Models</a> 被 <b>IEEE Big Data 2024</b> 录用。 </li>
<li><span>2024 年 11 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/GIDCL-SIGMOD25.pdf">GIDCL: A Graph-Enhanced Interpretable Data Cleaning Framework with Large Language Models</a> 被 <b>SIGMOD 2025</b> 录用。 </li>
<li><span>2024 年 8 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/MELD_KDD24.pdf">Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing</a> 被 <b>KDD 2024</b> 录用为 oral paper。 </li>
<li><span>2024 年 6 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/ENRICH-VLDB24.pdf">Enriching Relations with Additional Attributes for ER</a> 被 <b>VLDB 2024</b> 录用。 </li>
<li><span>2024 年 3 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/DASFAA_Camera_Ready.pdf">A Retrieval-Augmented Framework for Tabular Interpretation with Large Language Model</a> 被 <b>DASFAA 2024</b> 录用。 </li>
<li><span>2023 年 10 月</span> 论文 <a href="https://authurlord.github.io/files/Conference/SPLIT-SIGMOD24.pdf">Splitting Tuples of Mismatched Entities</a> 被 <b>SIGMOD 2024</b> 录用。 </li>
<li><span>2021 年 12 月</span> 以研究实习生身份加入<a href="https://en.sics.ac.cn">深圳计算科学研究院</a>（SICS）。 </li>
</ul>

# 交互演示
{: #demos }

{% include interactive-demos.html %}

# 代表性论文
（\*：通讯作者）

{% include paper-entry.html key="dynagraph" %}

{% include paper-entry.html key="meld-ds" %}

{% include paper-entry.html key="pascal" %}

{% include paper-entry.html key="structinf" %}

Yang Liu, **Mengyi Yan**\*, Jiao Xue, Weilong Ren, Yutong Ye, Haoyi Zhou, Jianxin Li\*, Zhumin Chen，SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing，*IEEE International Conference on Data Engineering (ICDE)*，2026. [论文](https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf) [代码](https://github.com/authurlord/SPARQ)

**Mengyi Yan**, Yaoshu Wang\*, Yue Wang, Xiaoye Miao, Jianxin Li，GIDCL: A Graph-Enhanced Interpretable Data Cleaning Framework with Large Language Models，*ACM SIGMOD International Conference on Management of Data (SIGMOD)*，2025. [论文](https://github.com/SICS-Fundamental-Research-Center/GIDCL/blob/main/supplementary/GIDCL_Revision_v6_appendix.pdf) [正式版](https://doi.org/10.1145/3698811)

**Mengyi Yan**, Wenfei Fan, Yaoshu Wang, Min Xie\*，Enriching Relations with Additional Attributes for ER，*Proceedings of the VLDB Endowment (VLDB)*，2024. [论文](https://dl.acm.org/doi/10.14778/3681954.3681987)

**Mengyi Yan**, Yaoshu Wang\*, Kehan Pang, Min Xie, Jianxin Li\*，Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing，*ACM SIGKDD Conference on Knowledge Discovery and Data Mining (SIGKDD)*，2024. [论文](https://dl.acm.org/doi/10.1145/3637528.3671873)

**Mengyi Yan**, Weilong Ren\*, Yaoshu Wang, Jianxin Li\*，A Retrieval-Augmented Framework for Tabular Interpretation with Large Language Model，*Database Systems for Advanced Applications (DASFAA)*，2024. [论文](https://github.com/SICS-Fundamental-Research-Center/RAFL/blob/master/supplementary/DASFAA_Camera_Ready.pdf)

[查看完整论文列表 →](/publications/)

# 科研项目

- **国家自然科学基金青年科学基金项目（C 类）** · 主持<br>
  低成本约束下归因驱动的垂域大模型数据治理理论与方法研究<br>
  2027 年 1 月至 2029 年 12 月
- **山东省自然科学基金青年科学基金项目（C 类）** · 主持<br>
  任务向量驱动的垂直领域大模型低资源适配方法研究<br>
  2026 年 7 月至 2029 年 6 月

# 学术报告与海报
{: #talks }

{% include research-talks.html %}

# 学术服务

担任 KDD、ICLR、NeurIPS、ICDE、AAAI 等会议及《计算机学报》、*IEEE Transactions on Computers*、*Frontiers of Computer Science* 等期刊的审稿人。

# 承担课程

- **数据库系统**（本科生）
- **大数据系统**（本科生）
- **深度学习**（研究生）

# 联系方式

[yanmy@sdu.edu.cn](mailto:yanmy@sdu.edu.cn)、[yanmy1008@buaa.edu.cn](mailto:yanmy1008@buaa.edu.cn) 或 [yanmy1008@gmail.com](mailto:yanmy1008@gmail.com)。
