---
permalink: /
title: "About Me"
excerpt: "Homepage"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
    :root {
      font-size: 16px; /* 默认16px，改为18px（所有rem单位会按比例缩放） */
    }
</style>

I am **Mengyi Yan**, an Assistant Professor and master's supervisor at the [School of Artificial Intelligence, Shandong University](https://www.ai.sdu.edu.cn/). I also hold a joint appointment as a graduate supervisor at the [Shandong Academy of Artificial Intelligence](https://www.ai.sdu.edu.cn/info/1088/1520.htm).

I received my Ph.D. from the [School of Computer Science and Engineering](https://scse.buaa.edu.cn/) at Beihang University in June 2025, advised by [Prof. Jianxin Li](https://scse.buaa.edu.cn/info/1546/10597.htm). I earned my bachelor's degree from Beihang's [School of Mathematical Sciences](https://math.buaa.edu.cn/) in 2017. During my Ph.D., I was a research intern at the [Shenzhen Institute of Computing Sciences](https://en.sics.ac.cn).

I study databases and data governance, training data evaluation for large language models, and AI agents for data-intensive tasks.

You can reach me at [yanmy@sdu.edu.cn](mailto:yanmy@sdu.edu.cn), [yanmy1008@buaa.edu.cn](mailto:yanmy1008@buaa.edu.cn), or [yanmy1008@gmail.com](mailto:yanmy1008@gmail.com).

# News

<ul class="research-news" tabindex="0" aria-label="News">
<li><span>DEC 2026</span> <b>IEEE TKDE</b> accepted our work on low-resource data preprocessing (MELD-DS) as a regular paper.</li>
<li><span>SEP 2026</span> DynaGraph was accepted to <b>SIGMOD 2027</b> and published online in PACMMOD in December 2026. {% assign news_paper = site.publications | where: "paper_key", "dynagraph" | first %}{% include paper-links.html paper=news_paper %}</li>
<li><span>AUG 2026</span> Our paper on interactive text-to-SQL (PASCAL) was accepted to the <b>EMNLP 2026 Main Conference</b>. {% assign news_paper = site.publications | where: "paper_key", "pascal" | first %}{% include paper-links.html paper=news_paper %}</li>
<li><span>MAY 2026</span> Our paper on influence estimation for large language models (StructInf) was accepted to <b>KDD 2026</b>. {% assign news_paper = site.publications | where: "paper_key", "structinf" | first %}{% include paper-links.html paper=news_paper %}</li>
<li><span>FEB 2026</span> Our <a href="https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf">SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing</a> paper was accepted to <b>ICDE 2026</b>. </li>
<li><span>AUG 2025</span> Our  <a href="https://authurlord.github.io/files/Conference/PUER_EMNLP_Camera_Ready.pdf">PUER: Boosting Few-shot Positive-Unlabeled Entity Resolution with Reinforcement Learning</a> paper was accepted to <b>EMNLP 2025</b>. </li>
<li><span>Jul 2025</span> I joined the <a href="https://www.ai.sdu.edu.cn/">School of Artificial Intelligence at Shandong University</a> as an assistant professor. </li>
<li><span>JUN 2025</span> Our  <a href="https://authurlord.github.io/files/Journal/FUSER_FCS.pdf">Towards uncertainty-calibrated structural data enrichment with large language model for few-shot entity resolution</a> paper was accepted to <b>Frontiers of Computer Science, 2025</b>. </li>
<li><span>DEC 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/UEADB_BigData.pdf">Unsupervised Domain Adaptation for Entity Blocking Leveraging Large Language Models</a> paper was accepted to <b>IEEE Big Data 2024</b>. </li>
<li><span>NOV 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/GIDCL-SIGMOD25.pdf">GIDCL: A Graph-Enhanced Interpretable Data Cleaning Framework with Large Language Models</a> paper was accepted to <b>SIGMOD 2025</b>. </li>
<li><span>AUG 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/MELD_KDD24.pdf">Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing</a> paper was accepted to <b>KDD 2024</b> as oral paper. </li>
<li><span>JUN 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/ENRICH-VLDB24.pdf">Enriching Relations with Additional Attributes for ER</a> paper was accepted to <b>VLDB 2024</b> </li>
<li><span>MAR 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/DASFAA_Camera_Ready.pdf">A Retrieval-Augmented Framework for Tabular Interpretation with Large Language Model</a> paper was accepted to <b>DASFAA 2024</b>.</li>
<li><span>OCT 2023</span> Our  <a href="https://authurlord.github.io/files/Conference/SPLIT-SIGMOD24.pdf">Splitting Tuples of Mismatched Entities</a> paper was accepted to <b>SIGMOD 2024</b>.</li>
<li><span>Dec 2021</span> I joined <a href="https://en.sics.ac.cn">Shenzhen Institute of Computing Science</a> (SICS) as a research intern. </li>
</ul>

# Interactive Demos

{% include interactive-demos.html %}

# Selected Publications
\* Corresponding author

{% include paper-entry.html key="dynagraph" %}

{% include paper-entry.html key="meld-ds" %}

{% include paper-entry.html key="pascal" %}

{% include paper-entry.html key="structinf" %}

Yang Liu, **Mengyi Yan**\*, Jiao Xue, Weilong Ren, Yutong Ye, Haoyi Zhou, Jianxin Li\*, and Zhumin Chen, SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing, *IEEE International Conference on Data Engineering (ICDE)*, 2026. [Paper](https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf) [Code](https://github.com/authurlord/SPARQ)

**Mengyi Yan**, Yaoshu Wang\*, Yue Wang, Xiaoye Miao, and Jianxin Li, GIDCL: A Graph-Enhanced Interpretable Data Cleaning Framework with Large Language Models, *ACM SIGMOD International Conference on Management of Data (SIGMOD)*, 2025. [Link](https://github.com/SICS-Fundamental-Research-Center/GIDCL/blob/main/supplementary/GIDCL_Revision_v6_appendix.pdf) [Camera-Ready](https://doi.org/10.1145/3698811)

**Mengyi Yan**, Wenfei Fan, Yaoshu Wang, and Min Xie\*, Enriching Relations with Additional Attributes for ER, *Proceedings of the VLDB Endowment (VLDB)*, 2024. [Link](https://dl.acm.org/doi/10.14778/3681954.3681987)

**Mengyi Yan**, Yaoshu Wang\*, Kehan Pang, Min Xie, and Jianxin Li\*, Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing, *ACM SIGKDD Conference on Knowledge Discovery and Data Mining (SIGKDD)*, 2024. [Link](https://dl.acm.org/doi/10.1145/3637528.3671873)

**Mengyi Yan**, Weilong Ren\*, Yaoshu Wang, and Jianxin Li\*, A Retrieval-Augmented Framework for Tabular Interpretation with Large Language Model, *Database Systems for Advanced Applications (DASFAA)*, 2024. [Link](https://github.com/SICS-Fundamental-Research-Center/RAFL/blob/master/supplementary/DASFAA_Camera_Ready.pdf)

[View all publications →](/publications/)

# Research Interests

### Cost-Efficient Data Preprocessing and Reasoning for Data-Centric AI

I study how smaller, locally deployed language models can clean and interpret tables with fewer labels and less computation. I also work on retrieving the right evidence for database queries and scheduling GraphRAG requests under latency constraints. See [[SIGMOD'27](https://doi.org/10.1145/3856329), [EMNLP'26](https://aclanthology.org/2026.emnlp-main.465/), [ICDE'26](https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf), [KDD'24](https://authurlord.github.io/files/Conference/MELD_KDD24.pdf), [DASFAA'24](https://authurlord.github.io/files/Conference/DASFAA_Camera_Ready.pdf), [BigData'24](https://authurlord.github.io/files/Conference/UEADB_BigData.pdf) and [EMNLP'25](https://authurlord.github.io/files/Conference/PUER_EMNLP_Camera_Ready.pdf)].

### Data Cleaning
I use knowledge graphs and language model agents to detect errors and recover missing information in relational data. See [[SIGMOD'25](https://authurlord.github.io/files/Conference/GIDCL-SIGMOD25.pdf), [SIGMOD'24](https://authurlord.github.io/files/Conference/SPLIT-SIGMOD24.pdf), [VLDB'24](https://authurlord.github.io/files/Conference/ENRICH-VLDB24.pdf)]

### Data Evaluation, Influence Estimation, and Synthesis for LLMs
I study how individual training examples affect a model’s predictions. I use influence functions, uncertainty estimates, and submodular optimization to identify redundant data and select examples for pretraining and domain adaptation. See [[KDD'26](https://doi.org/10.1145/3770855.3817953), [FCS'25](https://authurlord.github.io/files/Journal/FUSER_FCS.pdf), [AIJ'23](https://doi.org/10.1016/j.artint.2023.103886) and [arxiv](https://arxiv.org/pdf/1711.09219)].

# Research Grants

- **National Natural Science Foundation of China (NSFC)** · PI<br>
  Young Scientists Fund (C), No. 62602389 · Jan 2027 – Dec 2029
- **Natural Science Foundation of Shandong Province** · PI<br>
  Young Scientists Fund (C), No. ZR2026QC1030 · Jul 2026 – Jun 2029

# Talks

[Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing](/files/Poster/MELD_Slide.pdf)
  * KDD 2024, Barcelona, Spain, August 2024


# Professional Service

External reviewer for KDD, NeurIPS, ICLR, AAAI, and ICDE.

# Teaching

- **Database Systems** (undergraduate)
- **Big Data Systems** (undergraduate)
- **Deep Learning** (graduate)
