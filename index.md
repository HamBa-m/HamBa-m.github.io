---
layout: single
title: "Hamza Ba-mohammed"
description: "Hamza Ba-mohammed — PhD Candidate at UM6P College of Computing researching adversarial robustness, observation perturbation propagation, and execution-time protection in cooperative MARL."
permalink: /
author_profile: true
classes: wide
---

I am a **PhD Candidate in Computer Science / Artificial Intelligence** at the [College of Computing (CC)](https://cc.um6p.ma/), [Mohammed VI Polytechnic University (UM6P)](https://um6p.ma/), Morocco. 

My research investigates **adversarial robustness in cooperative Multi-Agent Reinforcement Learning (MARL)**: *when autonomous agents coordinate in shared environments, how do localized observation perturbations propagate across interacting teammates, and how can we design adaptive, parameter-preserving execution-time defenses to guarantee collective resilience?*

I am co-supervised by [Prof. Mustapha Hedabou](https://scholar.google.com/citations?user=E-YKy3AAAAAJ&hl=en&oi=ao) (UM6P) and [Prof. Jamal Bentahar](https://scholar.google.com/citations?user=0P3u800AAAAJ&hl=en&oi=ao) (Khalifa University & Concordia University). Previously, I received a State-Engineer Diploma in Artificial Intelligence Engineering (accredited as equivalent to an M.Sc. in Engineering) from [ENSIAS](http://ensias.um5.ac.ma/), Rabat, following two years of intensive Classes Préparatoires (MPSI/MP) at Lycée Moulay Youssef.

<div class="action-buttons">
  <a href="/research/" class="btn btn--primary"><i class="fas fa-book-open"></i> Research & Publications</a>
  <a href="/cv/" class="btn btn--info"><i class="fas fa-file-alt"></i> Curriculum Vitae</a>
  <a href="https://scholar.google.com/citations?user=NdATUncAAAAJ" class="btn btn--inverse" target="_blank"><i class="fas fa-graduation-cap"></i> Google Scholar</a>
  <a href="https://orcid.org/0000-0003-1454-0801" class="btn btn--inverse" target="_blank"><i class="fab fa-orcid"></i> ORCID</a>
  <a href="https://github.com/hamba-m" class="btn btn--inverse" target="_blank"><i class="fab fa-github"></i> GitHub</a>
  <a href="mailto:hamza.bamohammed@um6p.ma" class="btn btn--inverse"><i class="fas fa-envelope"></i> Email</a>
</div>

---

### Research Focus: Adversarial Robustness in Cooperative Multi-Agent Learning

In cooperative multi-agent reinforcement learning (MARL), autonomous agents learn to coordinate in shared environments where individual decisions affect the entire group. When observations are deliberately manipulated, consequences need not remain confined to the targeted agent: a robot receiving corrupted sensor information may take inappropriate actions that force peers to react, either containing the disturbance or compounding its damage.

My research investigates the relationship between **individual vulnerability and collective performance** in cooperative teams:

* **Individual vs. Collective Consequences:** Analyzing how localized observation perturbations propagate through cooperative teams, and characterizing whether peer responses represent harmful disruption or useful compensation.
* **Team Organization (Heterogeneity & Communication):** Examining how differences in agents' learned behaviors (**behavioral heterogeneity**) and **inter-agent communication** influence team robustness, without assuming diversity alone guarantees resilience.
* **Adaptive Execution-Time Protection:** Developing defense mechanisms that operate during execution while **preserving pretrained policy parameters**. This line of inquiry explores principles of differentiated collective protection—such as artificial immune systems—with **multi-robot teams** as a prospective empirical direction.

---

### Recent News

{%- capture raw_news -%}
{%- for post in site.posts -%}
{{ post.date | date: "%Y-%m-%d" }}||<strong>[{{ post.date | date: "%b %Y" }}]</strong> Published <a href="{{ post.url | relative_url }}">{{ post.title }}</a>.
~~ITEM~~
{%- endfor -%}
{%- for item in site.data.news -%}
{{ item.date | date: "%Y-%m-%d" }}||<strong>[{{ item.date | date: "%b %Y" }}]</strong> {{ item.text }}
~~ITEM~~
{%- endfor -%}
{%- endcapture -%}
{%- assign sorted_news = raw_news | split: "~~ITEM~~" | sort | reverse -%}
<ul>
{%- assign shown = 0 -%}
{%- for entry in sorted_news -%}
  {%- assign clean_entry = entry | strip -%}
  {%- if clean_entry != "" and shown < 6 -%}
    {%- assign parts = clean_entry | split: "||" -%}
    <li>{{ parts[1] }}</li>
    {%- assign shown = shown | plus: 1 -%}
  {%- endif -%}
{%- endfor -%}
</ul>
