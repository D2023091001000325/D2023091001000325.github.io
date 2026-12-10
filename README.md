#👋 Hi, I'm 丁凡钧 (Dave Ding)
> 🎯 **Targeting CAS Computing Institute (6/15/32) · 081200**  
> 📌 11408 High Score Track · Reverse Adjustment Strategy  
> 🔥 WAKEATHON 2027 × IGARSS 2027 Dual-track Portfolio

---
---

## 🎓 Examination and status

| 项 | 内容 |
|---|---|
| 初试 | 11408（数一 · 英一 · 408），预估 350 |
| 主报 | 华北计算机系统工程研究所（电子六所 · 83001）· 0812 学硕 |
| 并行通道 | 反向调剂：中科院计算所 / 15 所 / 32 所 |
| 研究方向 | 可信 AI、工控智能、LLM 推理安全、Agent 权限与执行防护 |
| 学籍 | 华东交通大学 2023.09.01 – 2027.07.15；**所有赛事身份以报名节点学信网为准** |

---

## 🎯 Experience Matrix

| 项目 | 定位 | 关键结果 |
|---|---|---|
| **AgentGuard**（2026.12– ） | Agent 安全防御主线 · 单人核心 | SGLang + Qwen-7B INT4 纯 CPU 部署（32GB / 无独显，9 tok/s）；前置拦截 → 实时校验 → 事后归因三层；150 条越界测试集，三层联合检出率 ≥85%，单层延迟 <200ms，正常任务通过率 ≥90% |
| **昌北大学城交通数字孪生**（2026.10– ） | 时空建模 · **拟投 IGARSS 2027** | 高德 GIS 感知 → 路网图建模 → SUMO 微观仿真 → 治理策略推演；真实 OD 注入，输出延误 / 排队长度 / 饱和度；全国大学生仿真建模挑战赛 2026 参赛作品 |
| **赣粤大运河数字管控平台**（2024.08–2025.04） | 数据管道 · 边缘推理 | WSN 缺失值补全与异常跳变剔除；Granger 因果先验 Causal-GCN 轨迹异常评分，树莓派 4 边缘优化；下游输入准确率 98%，F1=0.937；软著 2025SR0700796 |
| **BOM 料号清洗与缺口攻坚**（2026.10– ） | 规则治理 · 人机边界 | 飞书 4×AI 字段 + 置信度分档（<80 标黄 / ≥0.9 且非车规医疗才放开采纳）；误洗率 1.5% 红线自动回滚；缺口周期 5 天 → 24 小时 |
| **MathCheck 国际竞赛合规校验**（2026.09– ） | 规则引擎 · 本地优先 | 10 项规则全数据化、三态判定、±45 天临界复核；95KB 单文件零依赖，6 组 33 项断言全过，本地判定 ≤300ms |

> 方法论同构：**规则在前、模型在后；AI 出判定、人出签名。** 先拆「数据可信度 → 流程可追溯性 → 责任归属」三层边界，再决定自动化到哪一步、人工复核在哪一步。

---

## 🗂️ Experiment Launching Window · Three Period

| 阶段 | 时间 | 关键节点 |
|---|---|---|
| **序幕 · 小试牛刀** | 2026.10 – 12 | 10.8 窗口期开启（提前锚定 22 岁生日，为 10.9 预报名 / 10.15 正式报名留缓冲）→ 10.16 全国仿真建模挑战赛 → 11 亚太杯黑客松 → 11.26 感恩节中点（不放假窗口，用于碎片练手）→ **12.19 初试** |
| **正篇 · 核心攻坚** | 2027.1 – 10 | 1.11–1.17 SGLang 线上黑客松（LLM 推理优化，Agent 项目底层）｜1.18–2.4 十八天外出专项：红色研学 → 雾客松·广州站志愿者 → 线下带队 → 美赛 → 雅思｜**4.15–5.31 AI 智能体争霸赛（全年主战场，Agent 助理赛道，Prompt 注入检测 / 权限隔离）**｜6.18 TCAMP 高校组报名（本科应届在读锁定资格）→ 8 月训练营｜9 月 Agent 应用创新赛（研究生新生身份）｜10 月华为 ICT 大赛 2027–2028 启动 |
| **尾声 · 沉淀** | 2028 年初 | ICT 赛季收官 → 《年度科研实践报告》：区分选手成果与志愿者观察记录，汇总为复试 / 调剂系统材料 |

**1 月并行优先级（硬红线）**：`SGLang 技术攻坚 ＞ 美赛 ＞ 志愿者 ＞ 雅思`

---

## 🔥Dividing strategy：Participant vs Volunteer

| 身份 | 承载赛事 | 产出 | 用途 |
|---|---|---|---|
| **选手**（重技术深度） | 仿真建模、SGLang 黑客松、AI 智能体争霸赛、美赛、ICT 大赛 | 代码 / 系统 / 报告 / 奖项 | 复试硬筹码，直接证明工程与科研能力 |
| **志愿者**（重行业视野） | 雾客松 · 广州站（线上筛选 + 队友线下代跑） | 赛事运营逻辑、优秀 Agent 项目观察、评审视角 | 不占核心攻坚精力，反哺 4 月主战场选题与包装 |

> **取舍逻辑**：创意类赛事转化价值低 → 转志愿者；算力、安全类硬核赛事 → 全力以选手身份冲刺。

---
## 🗂️ Repository Matrix

| # | Repository | Role | Status | Link |
|---|-----------|------|--------|------|
| 📋 | **reverse-adjustment-11408** | 复试作品集总览（门面） | Active | [→ Enter](https://github.com/D2023091001000325/reverse-adjustment-11408) |
| 🔧 | **minirange-xinjiang-range** | MiniRange 工程主仓（黑客松代码） | Active | [→ Enter](https://github.com/D2023091001000325/minirange-xinjiang-range) |
| 🚪 | **11408-adjustment-Portfolio-minirange** | MiniRange 专属入口/跳转页 | Active | [→ Enter](https://github.com/D2023091001000325/11408-adjustment-Portfolio-minirange) |
| 📄 | **igarss2027-rs-groundsec** | IGARSS 2027 摘要+投稿证据 | Submitted | [→ Enter](https://github.com/D2023091001000325/igarss2027-rs-groundsec) |
| 🔥 | **hacksgiving-2026-portfolio** | Hacksgiving 爆改经历+拿来主义 | Archived | [→ Enter](https://github.com/D2023091001000325/hacksgiving-2026-portfolio) |
| 🔄 | **wakeathon-auto-standby** | 参赛者+志愿者自动候补机制 | Active | [→ Enter](https://github.com/D2023091001000325/wakeathon-auto-standby) |


> 代码只进工程主仓；门面仓与入口仓仅作导航，不放 `.py` / `Dockerfile`。
> 考试成绩方考研材料仓库：不放主仓库
> 方法论同构：**规则在前、模型在后；AI 出判定、人出签名。** 先拆「数据可信度 → 流程可追溯性 → 责任归属」三层边界，再决定自动化到哪一步、人工复核在哪一步。
---

## personal discipline

1. 所有赛事身份以**报名节点学信网学籍**为准，提前留存学生证 / 学籍截图（TCAMP 6.18 报名时学籍有效至 7.15）。
2. 1 月多线程严格按 `SGLang ＞ 美赛 ＞ 志愿者 ＞ 雅思` 分配精力。
3. **4 月智能体争霸赛不临时换题**，始终锁定 LLM 安全 / 推理防护，对齐信工所与电子六所方向。
4. 全部材料统一归档，最终汇总为年度报告，避免项目零散、无法系统展示。

---

## Personal Describe

- **开幕锚点**：主动把生日锚点前移，掌控时间节奏而非被动跟随节点。
- **不放假窗口**：西方节日不放假，恰好是抢碎片时间练手的社会空闲窗口，而非节日庆祝。
- **18 天外出**：把 2027 届「18 立鸿志」从仪式重构成「愿意长期异地实践、出差攻坚」的能力，与同龄毕业生同步站在新起点。
- **任何单点依赖都有风险**：参赛者 + 志愿者并行、工程 + 学术双线、多架构适配，都是同一套冗余设计。

---

## Last Happpened

- **竞赛**：华数杯全国大学生数学建模竞赛 · 国家三等奖（2026）；全国大学生仿真建模挑战赛 2026 参赛；国际大学生数学建模竞赛（2027.1）
- **软著**：《赣鄱大运河港口调度系统》2025SR0700796
- **课程**：数据结构 90 · 高等数学 89 · Linux 操作系统 88 · 大数据技术基础 87
- **技术栈**：Python / C++ / PyTorch / GNN / Transformer / SGLang / llama.cpp / GGUF·INT4 / WSL2 / Linux / Git / PostGIS / GDAL / SUMO / YAML
- **英文**：可无障碍阅读海外 AI / 安全 / 遥感前沿论文与研报


---


## 🗂️ Repository Matrix

| # | Repository | Role | Status | Link |
|---|-----------|------|--------|------|
| 📋 | **reverse-adjustment-11408** | 复试作品集总览（门面） | Active | [→ Enter](https://github.com/D2023091001000325/reverse-adjustment-11408) |
| 🔧 | **minirange-xinjiang-range** | MiniRange 工程主仓（黑客松代码） | Active | [→ Enter](https://github.com/D2023091001000325/minirange-xinjiang-range) |
| 🚪 | **11408-adjustment-Portfolio-minirange** | MiniRange 专属入口/跳转页 | Active | [→ Enter](https://github.com/D2023091001000325/11408-adjustment-Portfolio-minirange) |
| 📄 | **igarss2027-rs-groundsec** | IGARSS 2027 摘要+投稿证据 | Submitted | [→ Enter](https://github.com/D2023091001000325/igarss2027-rs-groundsec) |
| 🔥 | **hacksgiving-2026-portfolio** | Hacksgiving 爆改经历+拿来主义 | Archived | [→ Enter](https://github.com/D2023091001000325/hacksgiving-2026-portfolio) |
| 🔄 | **wakeathon-auto-standby** | 参赛者+志愿者自动候补机制 | Active | [→ Enter](https://github.com/D2023091001000325/wakeathon-auto-standby) |

---




## 🗂️ Insight Ability

| Phase | Key Action | Insight |
|-------|-----------|---------|
| 仿真建模 | 系统仿真基础 | 工程思维启蒙 |
| 亚太杯数模 | 英文赛道、论文包装 | 评价导向的局限 |
| Hacksgiving | 数模→黑客松爆改、办外汇卡参赛 | 项目作品 ≠ 劳动力商品，不受经济周期影响 |
| MiniRange | 信创靶场开发 | 工程落地能力 |
| WAKEATHON | 现场 Demo + 自动候补出场 | 冗余设计 = 工程思维 |
| IGARSS | 学术摘要投稿 | 学术表达 = 加分项 |

---

## ⚔️ Dual-track Strategy

┌─────────────────────────┐

│     MiniRange 底座       │

│  (一份产出，两份收益)     │

└───────┬───────┬─────────┘

│       │       │         │

┌───────▼───┐ ┌─▼──────────┐

│  矛：工程  │ │  盾：学术   │

│ WAKEATHON │ │  IGARSS    │

│ 现场Demo  │ │ 摘要投稿   │

│ 可运行代码│ │ Submitted  │

└───────────┘ └────────────┘

---

## 🏷️ Tags

`11408` · `数一+英一+408` · `反向调剂` · `中科院计算所` · `6所/15所/32所` · `信创安全` · `工控靶场` · `遥感地面站` · `WAKEATHON-2027` · `IGARSS-2027` · `Docker多架构` · `飞桨PaddlePaddle` · `LLM评测` · `SBOM离线扫描`

---

## 📫 Contact

- 📧 Personal Email: dingfanjun1014@outlook.com
- 📧 Student Email: 2023091001000325@ecjtu.edu.cn
- 🎂 Born: 2004.10.14
- 🎓 Expected Graduation: 2027.07.15
- 📍 Location: Nanchang,Jiangxi,China | East China Jiaotong University
- 📱 Telephone: +86 193 1851 4678
- 📧 Acknowlegment:Co contributor：https://tidalboundary.cn，the member of my SGLang team
---完整成绩单：详见复试简历（不在公开页展示）

## 🧠 Core Philosophy

> **"学历是入场券，项目是差异化武器。工程能力是硬通货，学术视野是加分项。"**

> **"任何单点依赖都有风险。冗余设计不是保守，是工程思维。"**

> **"重组能力 > 原创能力。在别人看不到的连接点上创造价值。"**

> **"宁可白天把口径打透，也不在凌晨用一封邮件制造「已闭环」的错觉。"**

> **"I'm not here to be judged. I'm here to demonstrate my project management capability."**

---

