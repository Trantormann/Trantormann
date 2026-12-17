# Ziming Liu

Artificial Intelligence undergraduate at Xidian University, expected to graduate in June 2028.  
Research interests: LLM agents, multilingual audio–text retrieval, medical imaging, and reinforcement learning.

**English** · [简体中文](README.zh-CN.md)

[Education](#education) · [Research](#research) · [Projects](#projects) · [Student Work](#student-work) · [Honors and Awards](#honors-and-awards) · [Skills](#skills) · [GitHub](#github)

---

## Education

**Xidian University** — Artificial Intelligence (Undergraduate) · Expected graduation: June 2028

- **GPA:** 3.9 / 4.0 (90.7)
- **English:** CET-6 660
- **Core courses:** Machine Learning, Deep Learning, Pattern Recognition, Data Structures, Introduction to Artificial Intelligence, Algorithm Design and Analysis, Databases, Computer Organization and Architecture

## Research

### Baseline Reconstruction for Multilingual Audio–Text Retrieval

*First author · ICASSP 2027 (CCF-B) · Under review*

- **Problem.** Multilingual audio–text retrieval has largely been framed as a modeling problem, yet the simplest baseline—translating the query into English and using a frozen English model—has not been systematically evaluated.
- **Work.** Built a controlled 24-language evaluation benchmark. Frozen LAION-CLAP reaches only 0.8% mean R@1 on 23 non-English languages (14.7% on English), whereas query translation reaches 10.9%, outperforming all post-hoc alignment methods and exceeding the strongest trained model, GLAP, by 1.09 pp, winning on 23/23 languages. Compared three encoders: LAION-CLAP, e5, and GLAP. Independently built the data, ran 115 ridge-regression fits, wrote 103 scripts (7,123 lines of code), ran all experiments, and estimated confidence intervals by bootstrap resampling.
- **Contributions.** Used ridge probes to explain why post-hoc repair fails: the CLAP text tower lacks cross-lingual linear structure in 20/23 languages. Proposed the previously untested “translated query + frozen English model” baseline and a closed-form stitch that combines an e5→CLAP ridge mapping with per-language gating, improving results on 22/23 languages.

### Auditing Residual-Obligation Settlement in Tool-Using Agents

*First author · Manuscript in preparation*

- **Problem.** Existing evaluation of tool-using agents checks only whether goal states are reached, counting transactions that were promised but not settled—for example, refunds recorded but not received, duplicate charges, or unprocessed return refunds—as successes. On 839 τ-bench trajectories, 110 of 544 reported successes are false successes (20.2%; 95% CI 9.2–32.7).
- **Work.** Based on the frozen τ-bench task set and episode logs, independently proposed 8 obligation templates and a four-valued verdict, designed an isolation contract between auditing and evaluation, built a two-service testbed with 4 tool endpoints and 2 audit endpoints plus 139 unit tests, and organized 2 annotators to label 177 cases each (agreement κ 0.981–1.000).
- **Contributions.** Measured the gap between “goal achieved” and “obligation settled”; proposed an ex-post settlement specification to determine task status over feasible execution sets; defined isolation rules between auditing and evaluation.

### Xidian IPIU Lab · Facial Pain Dataset Construction and RL + ViT Integration

*In progress, planned submission*

- **Problem.** Existing pain datasets have small sample sizes, pain tokens are difficult to select, and grading results are unstable; the group aims to build a new model on a large set of high-quality facial samples.
- **Work.** Responsible for collecting, cleaning, and annotating a ~10k-sample UNBC-like facial pain dataset: defined annotation guidelines, labeled pain intensity on a 0–7 scale (8 levels), ran full-process quality control, and participated in designing the baseline evaluation protocol. Also contributed to early facial-segmentation model screening and surveyed pain–facial-expression disentanglement algorithms.
- **Status.** Currently investigating how to integrate reinforcement learning into the training loop of ViT-style vision backbones. The dataset and evaluation protocol are ready; pain-grading metrics have been refined.

*Titles and review details of unpublished papers are withheld.*

## Projects

### Enterprise Procurement Manager Agent — Purchase–Sales Contract Review and Procurement Automation

*Enterprise project · Technical lead · Jul 2026*

- **Context.** Procurement and sales contracts use inconsistent formats; product models and prices are scattered throughout the body text; manual field lookup is time-consuming; user requests are colloquial and diverse.
- **Approach and role.** Built a multi-workflow Feishu agent on Debian 12 + Dify + MySQL + DeepSeek API. The workflow has 73 nodes and 77 edges, including 24 tool nodes and 12 code nodes (1,872 lines of Python). Led main-flow design and core nodes: intent decomposition and parsing, two-branch contract parsing, extraction of fields to compare, normalization of buyer and seller roles, requisition generation, and deterministic validation. Ensured the agent creates orders only when the contract is approved, the review passes, and the user has clear purchase intent.
- **Outcome.** Delivered an end-to-end agent usable in a real enterprise workflow. Received the sole Outstanding Team Award for the period and an Outstanding Individual Third Prize.

### Equipment Alerting and Monitoring Platform — Time-Series Anomaly Detection for Industrial Equipment

*Enterprise-sponsored project · Team (3/5) · Sep 2026 – Present*

- **Context.** Industrial equipment condition data has poor timeliness and few anomaly samples; after an anomaly, it is difficult to quickly locate the affected device and the failing stage.
- **Work.** Participated in building a time-series alerting and monitoring platform; handled data cleaning and feature construction, scored equipment condition with time-series models, and implemented tiered alerting.
- **Outcome.** Locates when a device begins to deviate from normal operating conditions, identifies potential fault points, and pushes alerts. Passed pre-acceptance.

### Cloud QQ Agent — AstrBot + OpenClaw Full-Stack Agent

*Independent project · Dec 2025 – Present*

- **Context.** Campus communication is concentrated on QQ, while notices and administrative inquiries are scattered. Manual replies are repetitive and slow; demand for a cloud-hosted agent service is high.
- **Work.** Deployed a full-stack multimodal agent on a Debian 12 cloud server with AstrBot. Connected to QQ through the OneBot v11 protocol and routed messages with a WebSocket client, enabling both group and private chats. Implemented message intake, intent analysis, tool calling, and multi-turn context management.
- **Outcome.** The agent runs stably in production. It has served 3,000+ person-times for students and faculty and sent 37,000+ messages to date.

### Campus Life Assistant — Coze AI WeChat Mini Program

*Team project · Project lead · Apr 2025*

- **Context.** Campus information entry points are fragmented: venue booking, facility rental, and document lookup are spread across multiple systems, raising the cost of finding information.
- **Approach and role.** Built an agent deployable as a WeChat Mini Program with Coze AI. Led the main Chatflow and Workflow and helped connect official campus service entry points and AI tool-calling interfaces.
- **Outcome.** Delivered a fast, familiar platform for accessing campus information and AI resources. Launched the Mini Program officially and won a university-level Second Prize in the “Xinghuo Cup” LLM Agent special track.

### Harmony Checking and Error Correction System with Python and LLM

*Team project (2/3) · Jun 2026*

- Combined harmony rules with LLM reasoning to verify score harmony rules and output error locations and correction suggestions.
- **Outcome.** Third Prize (college-level) in the “Digital Xidian” LLM Application Innovation Competition special track and the LLM Agent Development Challenge special track.

## Student Work

**Youth League Committee of Xidian University · Information Technology Development Department · Head**

- Coordinate the department's work; develop and maintain online workflows for student organizations; provide IT support for university- and league-level activities.
- Maintain business processes on the university WeCom platform, covering information maintenance and office workflows.
- Maintain the Youth League Committee website server and online office platform; manage workflow updates and coordinate work across sub-departments.

## Honors and Awards

| Level | Award | Result / Date |
| :---: | --- | --- |
| National | National Scholarship (2024–2025, 2025–2026 academic years) | Two consecutive years |
| Provincial/Ministerial | 13th “Challenge Cup” Shaanxi Provincial College Students' Entrepreneurship Plan Competition | First Prize · Jun 2026 |
| Provincial/Ministerial | 17th National College Mathematics Competition | Second Prize · Dec 2025 |
| Provincial/Ministerial | 2026 National College Mathematical Modeling Contest | Second Prize · Jun 2026 |
| Provincial/Ministerial | 2025 and 2026 National English Competition for College Students (NECCS) | Second Prize · May 2025 / May 2026 |
| University | University-level Outstanding Student Pacesetter / Outstanding Student | 2024–2025 / 2025–2026 academic years |
| University | Outstanding Communist Youth League Member / Outstanding League Cadre | Apr 2025 / Apr 2026 |
| University | “Xinghuo Cup” Agent Track | Second Prize · Jul 2025 |
| University | University Mathematical Modeling Contest | Second Prize · Apr 2026 |

## Skills

**Languages and tools:** `Python` `Linux` `MySQL` `Dify` `Ollama` `Coze AI` `Git` `GitHub`

**LLM applications:** Function Calling, Agent Workflow orchestration

**Engineering:** Basic server operations and configuration

**Certification:** Junior Engineer Certificate in Embodied Intelligence Theory and Practice

## GitHub

Static snapshot built with [ElysiaTools GitHub Profile README Studio](https://elysiatools.com/en/tools/github-profile-readme-studio) (Orbital / GitHub Dark) on 17 December 2026. Regenerate to update.

![Ziming Liu — AI undergraduate at Xidian University; 99 GitHub contributions; Python, Linux, MySQL, Dify, and Ollama.](assets/banner.svg)

![Profile overview: 13 public repositories, 5 followers, 4 stars across shown repositories, and 99 contributions; Python 9, TypeScript 1.](assets/stats.svg)

![Contribution calendar: 99 contributions across 19 active days between December 2025 and December 2026.](assets/contributions.svg)

![3D contribution skyline from 14 December 2025 to 17 December 2026.](assets/contributions-3d.svg)

![Selected repositories: astrbot_plugin_cs_news, LocalAI-Desktop, MM-maker, plan-monitor.](assets/projects.svg)

[astrbot_plugin_cs_news](https://github.com/Trantormann/astrbot_plugin_cs_news) · [LocalAI-Desktop](https://github.com/Trantormann/LocalAI-Desktop) · [MM-maker](https://github.com/Trantormann/MM-maker) · [plan-monitor](https://github.com/Trantormann/plan-monitor)

---

*Last updated: December 2026.*
