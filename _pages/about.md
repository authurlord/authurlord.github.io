---
permalink: /
title: "About Me"
lang: en
excerpt: "Mengyi Yan, Shandong University. Data valuation, LLM post-training, structured data question answering, data agents, and data quality."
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

I am **Mengyi Yan**, an Assistant Professor and master's supervisor at the [School of Artificial Intelligence, Shandong University](https://www.ai.sdu.edu.cn/). I am a member of Shandong University’s [General Artificial Intelligence Lab](https://gail.sdu.edu.cn/en/index.htm) and hold a joint appointment as a graduate supervisor at the [Shandong Academy of Artificial Intelligence](https://www.ai.sdu.edu.cn/info/1088/1520.htm).

I received my Ph.D. from the [School of Computer Science and Engineering](https://scse.buaa.edu.cn/) at Beihang University in June 2025, advised by [Prof. Jianxin Li](https://scse.buaa.edu.cn/info/1546/10597.htm). I earned my B.Sc. from Beihang's [School of Mathematical Sciences](https://math.buaa.edu.cn/) in 2017. During my Ph.D., I was a research intern at the [Shenzhen Institute of Computing Sciences](https://en.sics.ac.cn).

My research interests include **data valuation and LLM post-training**, **data agents and question answering over structured data**, and **data quality and entity resolution**.

<div class="student-intake">
  <strong>2027 master’s admissions</strong> · I expect to supervise <strong>1–2 new master’s students</strong> in 2027, subject to the school’s final allocation. If you are interested in the topics below, <a href="mailto:yanmy@sdu.edu.cn">email me</a> about a question you would like to study or a project you have worked on.
</div>

# Research Interests
{: #research }

### Data Valuation and LLM Post-Training

I study training data attribution and selection for large language models. I develop efficient methods that use influence functions to estimate how individual training examples affect performance across tasks. I currently study how data value changes during supervised fine-tuning and on-policy distillation, and how to adapt sampling and data mixtures to improve target skills while retaining prior capabilities.

<p class="research-refs" markdown="span"><span>[StructInf](https://doi.org/10.1145/3770855.3817953) (KDD 2026)</span><span>[MELD](https://doi.org/10.1145/3637528.3671873) (KDD 2024)</span><span>MELD-DS (accepted by TKDE)</span></p>

### Data Agents and Question Answering over Structured Data

My work spans table question answering, interactive text-to-SQL, and multi-hop reasoning over knowledge graphs. I study how agents interpret tables, select reasoning operators, identify missing information, and gather evidence across sources. I use execution feedback to verify and refine queries. I also investigate how to coordinate retrieval and inference to reduce latency under concurrent workloads.

<p class="research-refs" markdown="span"><span>[PASCAL](https://aclanthology.org/2026.emnlp-main.465/) (EMNLP 2026)</span><span>[SPARQ](https://doi.org/10.1109/ICDE65706.2026.00199) (ICDE 2026)</span><span>[DynaGraph](https://doi.org/10.1145/3856329) (SIGMOD 2027)</span><span>[RAFL](https://doi.org/10.1007/978-981-97-5779-4_23) (DASFAA 2024)</span></p>

### Data Quality and Entity Resolution

I develop methods for matching entities and splitting records that conflate distinct entities. I use knowledge graphs and text to enrich entity attributes, and domain adaptation and weak supervision to reduce labeling costs. I combine graph learning with language models to generate interpretable data cleaning rules.

<p class="research-refs" markdown="span"><span>[GIDCL](https://doi.org/10.1145/3698811) (SIGMOD 2025)</span><span>[PUER](https://aclanthology.org/2025.findings-emnlp.1336/) (EMNLP 2025 Findings)</span><span>[FUSER](https://doi.org/10.1007/s11704-025-41143-4) (FCS 2025)</span><span>[Tuple Splitting](https://doi.org/10.1145/3626763) (SIGMOD 2024)</span><span>[Relation Enrichment](https://doi.org/10.14778/3681954.3681987) (VLDB 2024)</span><span>[UDAEB](/files/Conference/UEADB_BigData.pdf) (IEEE Big Data 2024)</span></p>

# News

<ul class="research-news" tabindex="0" aria-label="News">
<li><span>DEC 2026</span> <b>IEEE TKDE</b> accepted our work on low-resource data preprocessing (MELD-DS) as a regular paper.</li>
<li><span>SEP 2026</span> DynaGraph was accepted to <b>SIGMOD 2027</b> and published online in PACMMOD in December 2026. {% assign news_paper = site.publications | where: "paper_key", "dynagraph" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>AUG 2026</span> Our paper on interactive text-to-SQL (PASCAL) was accepted to the <b>EMNLP 2026 Main Conference</b>. {% assign news_paper = site.publications | where: "paper_key", "pascal" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>MAY 2026</span> Our paper on influence estimation for large language models (StructInf) was accepted to <b>KDD 2026</b>. {% assign news_paper = site.publications | where: "paper_key", "structinf" | first %}{% include paper-links.html paper=news_paper compact=true %}</li>
<li><span>FEB 2026</span> Our <a href="https://authurlord.github.io/files/Conference/SPARQ_Camera_Ready.pdf">SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing</a> paper was accepted to <b>ICDE 2026</b>. </li>
<li><span>AUG 2025</span> Our  <a href="https://authurlord.github.io/files/Conference/PUER_EMNLP_Camera_Ready.pdf">PUER: Boosting Few-shot Positive-Unlabeled Entity Resolution with Reinforcement Learning</a> paper was accepted to <b>Findings of EMNLP 2025</b>. </li>
<li><span>JUL 2025</span> I joined the <a href="https://www.ai.sdu.edu.cn/">School of Artificial Intelligence at Shandong University</a> as an assistant professor. </li>
<li><span>JUN 2025</span> Our  <a href="https://authurlord.github.io/files/Journal/FUSER_FCS.pdf">Towards uncertainty-calibrated structural data enrichment with large language model for few-shot entity resolution</a> paper was accepted to <b>Frontiers of Computer Science, 2025</b>. </li>
<li><span>DEC 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/UEADB_BigData.pdf">Unsupervised Domain Adaptation for Entity Blocking Leveraging Large Language Models</a> paper was accepted to <b>IEEE Big Data 2024</b>. </li>
<li><span>NOV 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/GIDCL-SIGMOD25.pdf">GIDCL: A Graph-Enhanced Interpretable Data Cleaning Framework with Large Language Models</a> paper was accepted to <b>SIGMOD 2025</b>. </li>
<li><span>AUG 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/MELD_KDD24.pdf">Efficient Mixture of Experts based on Large Language Models for Low-Resource Data Preprocessing</a> paper was accepted to <b>KDD 2024</b> for an oral presentation. </li>
<li><span>JUN 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/ENRICH-VLDB24.pdf">Enriching Relations with Additional Attributes for ER</a> paper was accepted to <b>VLDB 2024</b> </li>
<li><span>MAR 2024</span> Our  <a href="https://authurlord.github.io/files/Conference/DASFAA_Camera_Ready.pdf">A Retrieval-Augmented Framework for Tabular Interpretation with Large Language Model</a> paper was accepted to <b>DASFAA 2024</b>.</li>
<li><span>OCT 2023</span> Our  <a href="https://authurlord.github.io/files/Conference/SPLIT-SIGMOD24.pdf">Splitting Tuples of Mismatched Entities</a> paper was accepted to <b>SIGMOD 2024</b>.</li>
<li><span>DEC 2021</span> I joined <a href="https://en.sics.ac.cn">Shenzhen Institute of Computing Sciences</a> (SICS) as a research intern. </li>
</ul>

# Interactive Demos
{: #demos }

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

# Research Grants

- **National Natural Science Foundation of China (NSFC)** · PI<br>
  Young Scientists Fund (C) · Jan 2027 – Dec 2029<br>
  Theory and Methods for Cost-Efficient, Attribution-Driven Data Governance in Domain-Specific LLMs
- **Natural Science Foundation of Shandong Province** · PI<br>
  Young Scientists Fund (C) · Jul 2026 – Jun 2029<br>
  Low-Resource Adaptation of Domain-Specific LLMs Using Task Vectors

# Talks and Posters
{: #talks }

{% include research-talks.html %}

# Professional Service

I review for KDD, ICLR, NeurIPS, ICDE, and AAAI, as well as the *Chinese Journal of Computers*, *IEEE Transactions on Computers*, and *Frontiers of Computer Science*.

# Teaching

- **Database Systems** (undergraduate)
- **Big Data Systems** (undergraduate)
- **Deep Learning** (graduate)

# Contact

You can reach me at [yanmy@sdu.edu.cn](mailto:yanmy@sdu.edu.cn), [yanmy1008@buaa.edu.cn](mailto:yanmy1008@buaa.edu.cn), or [yanmy1008@gmail.com](mailto:yanmy1008@gmail.com).
