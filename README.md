<h1 align="center">
  <a href="https://github.com/Trantormann">
    <img src="assets/typing.svg" alt="你好，我是刘子鸣" />
  </a>
</h1>

<p align="center"><b>西安电子科技大学 · 人工智能专业 · 2024 级本科</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Dify-1C64F2?style=flat-square" alt="Dify" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Coze%20AI-6C5CE7?style=flat-square" alt="Coze AI" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/github/followers/Trantormann?label=Followers&logo=github&style=flat-square&color=2F81F7" alt="GitHub Followers" />
</p>

<p align="center">
  <a href="#教育背景">教育背景</a> ·
  <a href="#科研经历">科研经历</a> ·
  <a href="#项目经历">项目经历</a> ·
  <a href="#学生工作">学生工作</a> ·
  <a href="#荣誉奖项">荣誉奖项</a> ·
  <a href="#技能">技能</a> ·
  <a href="#github-数据">GitHub 数据</a>
</p>

---

## 教育背景

**西安电子科技大学** — 人工智能（本科）｜预计 2028.06 毕业

- **GPA**：3.9 / 4.0（90.7）
- **英语水平**：CET-6 660
- **主修课程**：机器学习、深度学习、模式识别、数据结构、人工智能导论、算法设计与分析、数据库、计算机组成与体系结构

| 学年 | 学业排名 | 综合测评排名 |
| :---: | ---: | ---: |
| 2024–2025 | 4 / 282 | 1 / 282 |
| 2025–2026 | 4 / 152 | 3 / 152 |

## 科研经历

### 多语言音频—文本检索的基线重建

*第一作者 · ICASSP 2027（CCF-B）· 在审*

- **问题背景**：多语言音频—文本检索领域长期把多语言检索当作建模问题，却缺少对“把查询翻译成英语 + 冻结英语模型”这一最简基线的系统评估。
- **工作**：建立 24 语言受控评测，发现冻结 LAION-CLAP 在 23 种非英语语言上的平均 R@1 仅为 0.8%（英语 14.7%），而查询翻译达到 10.9%，超过所有事后对齐方法与最强训练模型 GLAP 1.09pp，在 23/23 种语言上全胜；对比 LAION-CLAP、e5、GLAP 三套编码器；独立完成数据构建、115 组 ridge 回归拟合、103 个脚本（7123 行代码）与全部实验，并使用 bootstrap 重采样给出置信区间。
- **论文贡献**：用 ridge 探针解释事后修复为何失效——CLAP 文本塔在 20/23 种语言上缺乏跨语言线性结构；提出“翻译查询 + 冻结英语模型”这一此前未被测试的基线；提出闭式 stitch，使用 e5→CLAP 的 ridge 映射配以逐语言门控，在 22/23 种语言上更优。

### 工具型 Agent 剩余义务结算的审计

*第一作者 · 撰写中 · 拟投 ASE（CCF-A）*

- **问题背景**：现有工具型 Agent 的任务完成评估只检查目标状态是否达成，对“承诺过但未结清”的事务（如退款已记录未到账、重复扣款、退货未退款）一律判为成功。在 τ-bench 的 839 条轨迹上测得：544 次成功中有 110 次为假成功，占 20.2%（95% CI 9.2–32.7）。
- **工作**：基于 τ-bench 冻结任务集与 episode 日志，独立提出 8 类义务模板与四值判决，设计审计与评测的隔离契约；自建含 4 个工具端点与 2 个审计端点的双服务测试床，并配套 139 项单元测试；组织 2 名标注者各标注 177 条，一致性 κ 0.981–1.000。
- **研究贡献**：测出“目标达成 ≠ 义务结清”的缺口；提出事后结算规范，在可行执行集上判定任务状态；设计审计与评测之间的隔离准则。

### 西电 IPIU 实验室 · 人脸疼痛数据集构建与 RL+ViT 融合

*ICCV 2027（CCF-A）· 在研，拟投*

- **问题背景**：现有疼痛数据集样本量小、疼痛 Token 难以选取，导致分级结果不稳定；课题组希望基于大量高质量人脸样本搭建新模型。
- **工作**：负责约 1 万样本类 UNBC 数据集的采集、清洗与标注：制定标注规范，按 0–7 共 8 级标注疼痛强度，完成全流程质检，并参与基线评测协议设计；同时参与前期人脸分割模型筛选，并行调研疼痛与面部表情解耦算法。
- **研究进展**：目前正调研将强化学习方法接入 ViT 类视觉主干的训练回路；数据集与评测协议已就绪，疼痛分级指标已完善。

> 注：未发表论文的具体标题与评审细节已隐去。

## 项目经历

### 企业采购经理 Agent — 采销合同审核与采购业务自动化

*企业项目 · 技术负责 · 2026.07*

- **背景**：企业采购与销售合同格式不统一，商品型号、价格分散在正文各处，人工定位字段耗时；用户需求口语化且繁杂。
- **方案与职责**：基于 Debian 12 + Dify + MySQL + DeepSeek API，搭建多 Workflow 聚合的飞书 Agent，全流程共 73 个节点、77 条连线，其中包含 24 个工具节点与 12 个代码节点（合计 1872 行 Python）。负责主流程设计与核心节点实现：主/子意图拆解与解析，双分支解析合同、抽取待比对字段、归一化甲乙双方角色，生成申请单并做确定性校验等，确保 Agent 只有在合同审批通过、审核无误且用户确有下单意图时才创建订单。
- **成果**：实现端到端 Agent 在企业真实业务场景中真实可用，获当期唯一优秀团队奖与优秀个人三等奖。

### 设备告警与监控平台 — 工业设备时序异常检测

*企业横向项目 · 团队（3/5） · 2026.09 – 至今*

- **背景**：现有工业设备状态数据时效性差、异常样本量少，出现异常后难以快速定位是哪台设备、哪个环节故障。
- **工作**：参与搭建基于时序数据的告警监控平台，在团队中负责数据清洗与特征构造，用时序模型对设备状态打分并分级告警。
- **成果**：实现对“哪台设备在什么时候开始偏离正常工况”的定位，以及潜在故障点识别与告警推送；项目已通过预验收。

### 云端 QQ Agent — AstrBot + OpenClaw 全栈智能体

*独立项目 · 2025.12 – 至今*

- **背景**：校内学生交流集中在 QQ 平台，通知与办事咨询散落分布，人工答疑重复、响应慢，学生对云端 Agent 服务需求迫切。
- **工作**：在云服务器（Debian 12）上基于 AstrBot 部署全栈多模态 Agent，通过 OneBot v11 协议连接 QQ 平台，并通过 WebSocket 客户端路由消息，打通 QQ 群聊与私聊双通道；实现消息接收、意图分析、工具调用与多轮上下文管理等功能。
- **成果**：实现 Agent 长期稳定运行，上线至今服务全校师生 3000+ 人次，累计发送消息 37000+ 条。

### 校园生活助手 — Coze AI 微信小程序

*团队项目 · 负责人 · 2025.04*

- **背景**：校园信息入口分散，场馆预约、设施租赁、资料查阅分散在多个系统，师生查找信息成本高。
- **方案与职责**：基于 Coze AI 编排可部署在微信小程序的 Agent，负责搭建主要 Chatflow 与 Workflow，协助对接校园官方服务入口与 AI 工具调用接口。
- **成果**：为全校师生搭建快速便捷、贴近使用习惯的信息访问与 AI 资源访问平台；实现小程序正式上线，并获“星火杯”大模型 Agent 专项赛校级二等奖。

### 基于 Python 与 LLM 的和声检查与纠错系统

*团队项目（2/3） · 2026.06*

- 将和声学规则与 LLM 推理结合，面向乐谱和声规则校验，输出错误位置与修改建议。
- 成果：获“数字西电”大模型应用创新赛专项赛、大模型智能体开发挑战专项赛院赛三等奖。

## 学生工作

**西安电子科技大学校团委 · 信息化建设部 · 部长**

- 统筹部门工作，面向团学组织线上工作流开展日常建设，为校级及团学活动提供信息化保障。
- 负责校内企业微信相关业务流程维护，涵盖信息维护与办公流程处理。
- 负责校团委官网服务器运行维护，以及线上办公平台的流程管理与更新，统筹各分部门工作。

## 荣誉奖项

| 级别 | 奖项 | 等级 / 时间 |
| :---: | --- | --- |
| 国家级 | 国家奖学金（2024–2025、2025–2026 年度） | 连续两年 |
| 省部级 | 第十三届“挑战杯”陕西省大学生创业计划竞赛 | 一等奖 · 2026.06 |
| 省部级 | 第十七届全国大学生数学竞赛 | 二等奖 · 2025.12 |
| 省部级 | 2026 年全国大学生数学建模竞赛 | 二等奖 · 2026.06 |
| 省部级 | 2025、2026 年全国大学生英语竞赛 | 二等奖 · 2025.05 / 2026.05 |
| 校级 | 校级优秀学生标兵 / 校级优秀学生 | 2024–2025 / 2025–2026 年度 |
| 校级 | 校级优秀共青团员 / 校级优秀共青团干部 | 2025.04 / 2026.04 |
| 校级 | “星火杯” Agent 专项赛 | 二等奖 · 2025.07 |
| 校级 | 数学建模校内赛 | 二等奖 · 2026.04 |

## 技能

**语言与工具**：`Python` `Linux` `MySQL` `Dify` `Ollama` `Coze AI` `Git` `GitHub`

**LLM 应用**：Function Calling、Agent Workflow 编排

**工程实践**：服务器基础运维与配置

**认证**：具身智能理论与实践初级工程师认证

## GitHub 数据

<p align="center">
  <img width="410" src="https://github-readme-stats.vercel.app/api?username=Trantormann&show_icons=true&hide_border=true&theme=graywhite&bg_color=0,ea6161,ffc64d,fffc4d,52fa5a&text_color=000000&icon_color=000000&title_color=000000&card_width=410&hide=prs,issues,contribs&rank_icon=github&locale=cn" alt="GitHub 统计数据" />
  <img width="410" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Trantormann&layout=compact&hide_border=true&theme=graywhite&bg_color=0,52fa5a,4dfcff,c64dff&text_color=000000&title_color=000000&card_width=410&langs_count=6&locale=cn" alt="常用编程语言" />
</p>

<p align="center">
  <img src="https://trophygithubreadmelang.cybee.dpdns.org/?username=Trantormann&theme=tokyonight&no-frame=true&no-bg=true&column=5&row=1&margin-w=8&margin-h=8&title=Commits,Repositories,Experience,Stars,Followers" alt="GitHub 成就奖杯" />
</p>

<p align="center">
  <img width="300" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Trantormann&theme=tokyonight" alt="GitHub 综合统计" />
  <img width="430" src="https://streak-stats.demolab.com?user=Trantormann&theme=tokyonight&hide_border=true" alt="GitHub 连续贡献" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Trantormann&theme=tokyo-night&hide_border=true&area=true" alt="近 31 天 GitHub 贡献趋势" />
</p>

---

<p align="center">
  <sub>最后更新：2026 年 12 月</sub>
  &nbsp;·&nbsp;
  <img src="https://komarev.com/ghpvc/?username=Trantormann&label=主页访问&color=2F81F7&style=flat-square" alt="主页访问量" />
</p>
