# weekly_top5_report_2026-12-27

- **统计周期**：`2026-12-21` 至 `2026-12-27`（连续完整 7 天）  
- **数据生成时间**：`2026-12-28 00:30:58`  

---

## 一、 核心榜单数据（榜单与首选应用）

### 1. Token 物理使用量前 5 模型

| 排名 | 模型名称 | 7天 Token 消耗 | 全平台消费份额占比 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) | **110.683 T** | **5.14%** | 73.5:1 | $0.2100 / $1.1000 | $0.0200 / $0.1800 | Hermes Agent (44.6%) |
| 2 | DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) | **29.679 T** | **2.14%** | 58.8:1 | $0.3000 / $1.2000 | $0.0200 / $0.1500 | Hermes Agent (44.6%) |
| 3 | DeepSeek: DeepSeek V4.1 Flash | **10.718 T** | **1.43%** | 42.1:1 | $0.0500 / $0.2400 | $0.0200 / $0.1800 | Hermes Agent (44.6%) |
| 4 | Tencent: Hy4.1 flash (TEE) | **9.636 T** | **0.07%** | 172.4:1 | $0.6000 / $2.4000 | $0.0350 / $0.1405 | Open Design (77.7%) |
| 5 | OpenAI: GPT-6 Luna | **7.446 T** | **1.40%** | 22.2:1 | $0.1000 / $0.5000 | $0.0500 / $0.2500 | Hermes Agent (33.5%) |

### 2. 全平台消费份额前 5 模型

| 排名 | 模型名称 | 全平台消费份额占比 | 7天 Token 消耗 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | Anthropic: Claude Opus 5.5 | **11.29%** | 5.233 T | 106.3:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (79.1%) |
| 2 | MoonshotAI: Kimi K3.1 Pro (TEE) | **7.36%** | 5.164 T | 82.3:1 | $2.7000 / $13.5000 | $0.1900 / $8.9276 | pi (42.3%) |
| 3 | OpenAI: GPT-6.3 Astra | **7.09%** | 1.135 T | 153.9:1 | $8.0000 / $40.0000 | $8.0000 / $40.0000 | Codex (42.1%) |
| 4 | Google: Gemini 4 Neon | **5.16%** | 2.707 T | 69.2:1 | $3.0000 / $15.0000 | $1.5000 / $7.5000 | pi (36.7%) |
| 5 | DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) | **5.14%** | 110.683 T | 73.5:1 | $0.2100 / $1.1000 | $0.0200 / $0.1800 | Hermes Agent (44.6%) |

### 3. 全平台消费份额前 5 厂商

| 排名 | 厂商名称 | 7天全平台消费份额占比 | 7天 Token 消耗总量 | 主力拉动模型 (单模型消费份额) |
|:---:|:---|:---:|:---:|:---|
| 1 | Anthropic | **30.08%** | 13.573 T | Claude Opus 5.5 (11.29%) |
| 2 | OpenAI | **19.25%** | 15.724 T | GPT-6.3 Astra (7.09%) |
| 3 | Google | **17.17%** | 9.456 T | Gemini 4 Neon (5.16%) |
| 4 | DeepSeek (深度求索) | **10.82%** | 155.866 T | DeepSeek V4.1 Flash 1214 (TEE) (5.14%) |
| 5 | 月之暗面 (Moonshot AI) | **8.35%** | 6.127 T | Kimi K3.1 Pro (TEE) (7.36%) |

---

## 二、 各模型详细指标数据

### 1. Token 使用量前 5 模型指标

#### 1.1 DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) (`deepseek/deepseek-v4.1-flash-20261214`)

- **总消耗 Token**：`110,683,427,359,028` (110.683T Tokens)
- **全平台消费份额占比**：`5.14%`
- **Token 输入/输出**：输入 Prompt `109,198,087,230,513` | 输出 Completion `1,485,340,128,515` | **I/O 比例：`73.52:1`**
- **官方标称单价**：标称输入 `$0.2100/M` | 标称输出 `$1.1000/M` | 缓存读取 `$0.0021/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.6%`，累计 `5.68T` tokens） | 2. **pi**（流量份额 `22.6%`，累计 `2.87T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.2 DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) (`deepseek/deepseek-v4.1-flash-20261017`)

- **总消耗 Token**：`29,678,819,093,605` (29.679T Tokens)
- **全平台消费份额占比**：`2.14%`
- **Token 输入/输出**：输入 Prompt `29,182,891,510,803` | 输出 Completion `495,927,582,802` | **I/O 比例：`58.85:1`**
- **官方标称单价**：标称输入 `$0.3000/M` | 标称输出 `$1.2000/M` | 缓存读取 `$0.0060/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.6%`，累计 `5.68T` tokens） | 2. **pi**（流量份额 `22.6%`，累计 `2.87T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.3 DeepSeek: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-20260910`)

- **总消耗 Token**：`10,717,612,973,053` (10.718T Tokens)
- **全平台消费份额占比**：`1.43%`
- **Token 输入/输出**：输入 Prompt `10,469,185,745,364` | 输出 Completion `248,427,227,689` | **I/O 比例：`42.14:1`**
- **官方标称单价**：标称输入 `$0.0500/M` | 标称输出 `$0.2400/M` | 缓存读取 `$0.0180/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.6%`，累计 `5.68T` tokens） | 2. **pi**（流量份额 `22.6%`，累计 `2.87T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.4 Tencent: Hy4.1 flash (TEE) (`tencent/hy4.1-flash-20261224`)

- **总消耗 Token**：`9,636,168,606,438` (9.636T Tokens)
- **全平台消费份额占比**：`0.07%`
- **Token 输入/输出**：输入 Prompt `9,580,598,639,321` | 输出 Completion `55,569,967,117` | **I/O 比例：`172.41:1`**
- **官方标称单价**：标称输入 `$0.6000/M` | 标称输出 `$2.4000/M` | 缓存读取 `$0.0600/M`
- **供应商实际最低单价**：实际输入 `$0.0350/M` (Tencent) | 实际输出 `$0.1405/M` (Tencent) | 活跃供应商端点数：`4` 家
- **偏好应用 (Top 2)**：1. **Open Design**（流量份额 `77.7%`，累计 `253.7B` tokens） | 2. **Hermes Agent**（流量份额 `7.7%`，累计 `25.0B` tokens）

#### 1.5 OpenAI: GPT-6 Luna (`openai/gpt-6-luna-20260922`)

- **总消耗 Token**：`7,446,225,346,819` (7.446T Tokens)
- **全平台消费份额占比**：`1.40%`
- **Token 输入/输出**：输入 Prompt `7,125,170,211,255` | 输出 Completion `321,055,135,564` | **I/O 比例：`22.19:1`**
- **官方标称单价**：标称输入 `$0.1000/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0100/M`
- **供应商实际最低单价**：实际输入 `$0.0500/M` (OpenAI) | 实际输出 `$0.2500/M` (OpenAI) | 活跃供应商端点数：`7` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `33.5%`，累计 `1.19T` tokens） | 2. **Codex**（流量份额 `25.8%`，累计 `914.0B` tokens）
- **优势细分场景**：`writing.translation_localization`

### 2. 全平台消费份额前 5 模型指标

#### 2.1 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **全平台消费份额占比**：**`11.29%`**
- **总消耗 Token**：`5,232,760,664,848` (5.233T Tokens) | 调用请求数：`51,236,943`
- **Token 输入/输出**：输入 Prompt `5,183,982,414,882` | 输出 Completion `48,778,249,966` | **I/O 比例：`106.28:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `79.1%`，累计 `13.41T` tokens） | 2. **pi**（流量份额 `12.3%`，累计 `2.08T` tokens）
- **优势细分场景**：`software.testing_verification`

#### 2.2 MoonshotAI: Kimi K3.1 Pro (TEE) (`moonshotai/kimi-k3.1-pro-20261023`)

- **全平台消费份额占比**：**`7.36%`**
- **总消耗 Token**：`5,164,456,665,502` (5.164T Tokens) | 调用请求数：`72,271,953`
- **Token 输入/输出**：输入 Prompt `5,102,454,630,384` | 输出 Completion `62,002,035,118` | **I/O 比例：`82.29:1`**
- **官方标称单价**：标称输入 `$2.7000/M` | 标称输出 `$13.5000/M` | 缓存读取 `$0.2700/M`
- **供应商实际最低单价**：实际输入 `$0.1900/M` (Relace) | 实际输出 `$8.9276/M` (Relace) | 活跃供应商端点数：`23` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `42.3%`，累计 `581.7B` tokens） | 2. **Claude Code**（流量份额 `23.0%`，累计 `316.6B` tokens）
- **优势细分场景**：`information.math_logic`

#### 2.3 OpenAI: GPT-6.3 Astra (`openai/gpt-6.3-astra-20261211`)

- **全平台消费份额占比**：**`7.09%`**
- **总消耗 Token**：`1,135,357,746,491` (1.135T Tokens) | 调用请求数：`17,435,004`
- **Token 输入/输出**：输入 Prompt `1,128,026,942,348` | 输出 Completion `7,330,804,143` | **I/O 比例：`153.87:1`**
- **官方标称单价**：标称输入 `$8.0000/M` | 标称输出 `$40.0000/M` | 缓存读取 `$0.4000/M`
- **供应商实际最低单价**：实际输入 `$8.0000/M` (Amazon Bedrock, Azure 等) | 实际输出 `$40.0000/M` (Amazon Bedrock, Azure 等) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **Codex**（流量份额 `42.1%`，累计 `437.0B` tokens） | 2. **pi**（流量份额 `18.0%`，累计 `186.5B` tokens）
- **优势细分场景**：`software.architecture_requirements_planning`

#### 2.4 Google: Gemini 4 Neon (`google/gemini-4-neon-20261118`)

- **全平台消费份额占比**：**`5.16%`**
- **总消耗 Token**：`2,706,742,664,340` (2.707T Tokens) | 调用请求数：`23,437,608`
- **Token 输入/输出**：输入 Prompt `2,668,182,411,945` | 输出 Completion `38,560,252,395` | **I/O 比例：`69.20:1`**
- **官方标称单价**：标称输入 `$3.0000/M` | 标称输出 `$15.0000/M` | 缓存读取 `$0.1500/M`
- **供应商实际最低单价**：实际输入 `$1.5000/M` (Google AI Studio) | 实际输出 `$7.5000/M` (Google AI Studio) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `36.7%`，累计 `1.19T` tokens） | 2. **Hermes Agent**（流量份额 `22.6%`，累计 `733.9B` tokens）
- **优势细分场景**：`software.refactoring_optimization`

#### 2.5 DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) (`deepseek/deepseek-v4.1-flash-20261214`)

- **全平台消费份额占比**：**`5.14%`**
- **总消耗 Token**：`110,683,427,359,028` (110.683T Tokens) | 调用请求数：`1,513,321,025`
- **Token 输入/输出**：输入 Prompt `109,198,087,230,513` | 输出 Completion `1,485,340,128,515` | **I/O 比例：`73.52:1`**
- **官方标称单价**：标称输入 `$0.2100/M` | 标称输出 `$1.1000/M` | 缓存读取 `$0.0021/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.6%`，累计 `5.68T` tokens） | 2. **pi**（流量份额 `22.6%`，累计 `2.87T` tokens）
- **优势细分场景**：`software.security_assessment`

---

## 三、 全平台任务场景大类与小类分布全景

> [!NOTE]
> **数据统计时间窗口说明**：全平台任务场景大类与小类分布数据来源于 OpenRouter 官方细分任务开销接口（`task-spend`）。根据接口元数据定义，其统计窗口为**过去 30 天滚动消费支出（Rolling 30-Day Window，`windowDays: 30`）**，以全平台各场景所消耗的美元金额为权重统计。该统计平滑了短期偶然波动，真实反映各模型在垂直生产场景与工作流中的中长期落地渗透情况（与周度榜单的 7 天滚动用量形成互补）。

### 1. 宏观大类分布概览

| 宏观大类 | 标识 Key | 全平台支出占比 | 细分小类数量 | 核心特征 |
|:---|:---:|:---:|:---:|:---|
| **Software** | `software` | **39.54%** | 10 个 | 相关业务场景 |
| **Data 数据处理加工** | `data` | **24.80%** | 7 个 | 非结构化数据抽取、格式清洗与转换 |
| **Information** | `information` | **12.36%** | 6 个 | 相关业务场景 |
| **Writing** | `writing` | **6.40%** | 4 个 | 相关业务场景 |
| **Assistance** | `assistance` | **6.34%** | 5 个 | 相关业务场景 |
| **Creative** | `creative` | **5.81%** | 2 个 | 相关业务场景 |
| **Media** | `media` | **4.58%** | 4 个 | 相关业务场景 |
| **Retrieval** | `retrieval` | **0.17%** | 2 个 | 相关业务场景 |

### 2. 全量大类与小类明细表

#### 2.1 Software（全平台支出：39.54%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `software.implementation` | 细分专业场景 | 16.96% | Claude Opus 5.5 (15.5%) |
| `software.debugging` | 细分专业场景 | 7.24% | Claude Opus 5.5 (18.0%) |
| `software.code_review` | 细分专业场景 | 4.32% | Claude Opus 5.5 (20.3%) |
| `software.testing_verification` | 细分专业场景 | 3.35% | Claude Opus 5.5 (29.1%) |
| `software.security_assessment` | 细分专业场景 | 2.64% | DeepSeek V4.1 Flash 1017 (TEE) (14.0%) |
| `software.infrastructure_devops` | 细分专业场景 | 1.62% | Claude Opus 5.5 (18.5%) |
| `software.architecture_requirements_planning` | 细分专业场景 | 1.36% | Claude Opus 5.5 (21.9%) |
| `software.code_explanation_documentation` | 细分专业场景 | 1.15% | Claude Opus 5.5 (24.3%) |
| `software.refactoring_optimization` | 细分专业场景 | 0.75% | Claude Opus 5.5 (20.5%) |
| `software.database_sql` | 细分专业场景 | 0.15% | Claude Sonnet 5.5 (12.7%) |

#### 2.2 Data 数据处理类（全平台支出：24.80%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `data.evaluation` | 细分专业场景 | 10.92% | Claude Opus 5.5 (13.2%) |
| `data.classification_tagging` | 细分专业场景 | 5.47% | jev-1.13-20260917 (7.3%) |
| `data.extraction` | 细分专业场景 | 4.41% | Gemini 4 Neon (8.6%) |
| `data.analysis` | 细分专业场景 | 2.26% | Claude Opus 5.5 (16.8%) |
| `data.transformation` | 细分专业场景 | 0.98% | Kimi K3.1 Pro (TEE) (9.6%) |
| `data.reconciliation_consolidation` | 细分专业场景 | 0.68% | Claude Opus 5.5 (16.8%) |
| `data.visualization` | 细分专业场景 | 0.08% | Claude Opus 5.5 (17.6%) |

#### 2.3 Information（全平台支出：12.36%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `information.context_grounded_qa` | 细分专业场景 | 3.83% | Claude Opus 5.5 (15.5%) |
| `information.research_synthesis` | 细分专业场景 | 3.50% | Claude Opus 5.5 (15.6%) |
| `information.planning_decision_support` | 细分专业场景 | 1.73% | Claude Opus 5.5 (16.6%) |
| `information.factual_qa` | 细分专业场景 | 1.49% | Kimi K3.1 Pro (TEE) (10.7%) |
| `information.math_logic` | 细分专业场景 | 1.09% | Kimi K3.1 Pro (TEE) (18.7%) |
| `information.explanation_tutoring` | 细分专业场景 | 0.73% | Claude Opus 5.5 (15.6%) |

#### 2.4 Writing（全平台支出：6.40%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `writing.drafting` | 细分专业场景 | 3.84% | Claude Opus 5.5 (12.3%) |
| `writing.rewriting_editing` | 细分专业场景 | 1.24% | Claude Opus 5.5 (17.4%) |
| `writing.summarization` | 细分专业场景 | 0.89% | Kimi K3.1 Pro (TEE) (17.7%) |
| `writing.translation_localization` | 细分专业场景 | 0.43% | Claude Sonnet 5.5 (6.9%) |

#### 2.5 Assistance（全平台支出：6.34%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `assistance.transactional_assistance` | 细分专业场景 | 2.21% | Claude Opus 5.5 (22.8%) |
| `assistance.service_issue_resolution` | 细分专业场景 | 1.82% | Claude Opus 5.5 (10.8%) |
| `assistance.workflow_control` | 细分专业场景 | 1.48% | Claude Opus 5.5 (23.8%) |
| `assistance.casual_conversation` | 细分专业场景 | 0.50% | Claude Opus 5.5 (19.8%) |
| `assistance.advice_coaching` | 细分专业场景 | 0.34% | Claude Opus 5.5 (12.4%) |

#### 2.6 Creative（全平台支出：5.81%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `creative.interactive_roleplay` | 细分专业场景 | 4.80% | Gemini 3.8 Flash (11.2%) |
| `creative.creative_writing` | 细分专业场景 | 1.01% | Claude Opus 5.5 (10.4%) |

#### 2.7 Media（全平台支出：4.58%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `media.image_generation_editing` | 细分专业场景 | 2.64% | Nano Banana 2 (Gemini 3.1 Flash Image) (22.7%) |
| `media.video_generation` | 细分专业场景 | 1.53% | Claude Opus 5.5 (13.5%) |
| `media.speech_transcription` | 细分专业场景 | 0.28% | Gemini 4 Argon (20.8%) |
| `media.speech_synthesis` | 细分专业场景 | 0.13% | gemini-3.8-flash-tts-20260922 (18.6%) |

#### 2.8 Retrieval（全平台支出：0.17%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `retrieval.reranking` | 细分专业场景 | 0.11% | Mistral Nemo (TEE) (23.4%) |
| `retrieval.embedding` | 细分专业场景 | 0.06% | text-embedding-3-large (25.2%) |

---

## 四、 榜单指标与分析方法论

本报告核心指标的统计定义与计算口径如下：

**1. 物理 Token 消耗与输入输出比（Input/Output Ratio）**：
设模型在统计周期内的提示词输入 Token 为 \(N_p\)，模型生成输出 Token 为 \(N_c\)，总物理消耗 \(T = N_p + N_c\)。
输入输出比 \(r\) 反映应用的典型交互模式：
\[ r = \frac{N_p}{N_c} \]

在智能体协作、代码重构等长上下文场景中，通常呈现极高的 \(r\)（如 50:1 至 100:1 以上）。

**2. 全平台消费份额占比（Platform Spend Share）**：
数据来源于 OpenRouter 官方 7 天滚动支出排行榜接口（`GET /api/frontend/v1/rankings/models?metric=spend`）。接口返回的 `rankingMetricValue` 直接给出了过去 7 天内各模型占全平台开发者总支出的相对比例：
\[ \text{Spend Share}_i = \text{rankingMetricValue}_i \times 100\% \]

该份额直接反映模型在全平台商业变现与开发者真实付费预算层面的市场占有率。

**3. 全平台厂商消费份额聚合方法（Vendor Spend Share Methodology）**：
厂商消费份额基于模型研发/发布厂商口径（Model Creator），通过将全平台所有模型的 7 天滚动支出指标（`rankingMetricValue`）按模型命名空间（Permaslug 组织名前缀）归集累加得出：
\[ \text{Spend Share}_{\text{Vendor}} = \sum_{m \in \text{Vendor}} \text{rankingMetricValue}_m \times 100\% \]

该指标揭示了平台开发者在各基础大模型厂商之间的真实付费预算分配与商业生态格局。

**4. 首选偏好应用流量份额（Top Apps Traffic Share）**：
OpenRouter 官方模型详情页中的 Top Apps 展示了各客户端自接入以来的全量累计消耗。为消除绝对累计量与 7 天统计周期之间的量纲差异，报告取前序主要应用的流量比重计算相对偏好份额：
\[ \text{Share}_i = \frac{\text{Tokens}_i}{\sum_{k \in \text{Top Apps}} \text{Tokens}_k} \times 100\% \]

**5. 优势细分场景与场景分布统计口径（Task Scenario Methodology）**：
- **数据源与接口**：来自 OpenRouter 官方细分任务支出接口（`GET /api/frontend/v1/rankings/task-spend`）。
- **统计时间窗口**：根据官方接口返回的 `windowDays: 30` 字段，统计基于**过去 30 天滚动窗口（Rolling 30-Day Window）**的全平台美元消费支出（Spend Share），而非 Token 数量。
- **指标作用与互补性**：核心榜单聚焦 7 天滚动用量以捕捉实时流量爆发；任务场景分布采用 30 天统计窗口以平滑短期偶然波动，揭示各模型在垂直领域生产环境与智能体流程中的中长期商业渗透与核心优势壁垒。各模型详细指标中的“优势细分场景”为该模型在过去 30 天内取得市场份额第一（Top 1）的细分任务标签（若无公开细分数据则不展示）。

**6. 模型标称单价与供应商实际最低单价统计口径（Pricing Methodology）**：
- **输入输出合并呈现口径**：榜单表格中采用 `输入单价 / 输出单价`（入/出）合并格式呈现，计量单位统一为美元每百万 Token（`$/M`）。
- **官方标称单价（Nominal Price）**：来源于 OpenRouter 官方模型元数据目录接口（`GET /api/v1/models`），为模型开发者或官方维护的标准参考基准定价。
- **供应商实际单价（Actual Provider Lowest Price）**：
  - 数据接口：来源于 OpenRouter 官方模型底层端点明细接口（`GET /api/v1/models/{model_id}/endpoints`）。
  - 统计逻辑：遍历该模型接入的所有底层推理供应商（如官方直连、第三方云服务商、托管推理集群等），过滤服务状态为活跃（`status == 0`）的端点，分别取所有可用供应商中的最低提示词输入单价（Min Prompt Price）与最低生成输出单价（Min Completion Price）：
    \[ P_{\text{actual, in}} = \min_{e \in \text{Active Endpoints}} P_{\text{prompt}}(e) \]
    \[ P_{\text{actual, out}} = \min_{e \in \text{Active Endpoints}} P_{\text{completion}}(e) \]
  - 现实意义：OpenRouter 采用多供应商路由机制，开发者可通过指定供应商优先级或特定通道获取显著低于标称价的底价算力（如输入单价折扣高达 68%）。该指标客观揭示了模型在生产部署中的供给侧极限底价与套利/降本空间。

