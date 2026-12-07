# weekly_top5_report_2026-12-06

- **统计周期**：`2026-11-30` 至 `2026-12-06`（连续完整 7 天）  
- **数据生成时间**：`2026-12-07 00:31:12`  

---

## 一、 核心榜单数据（榜单与首选应用）

### 1. Token 物理使用量前 5 模型

| 排名 | 模型名称 | 7天 Token 消耗 | 全平台消费份额占比 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) | **97.396 T** | **4.73%** | 81.5:1 | $0.3000 / $1.2000 | $0.0200 / $0.1500 | Hermes Agent (45.7%) |
| 2 | DeepSeek: DeepSeek V4.1 Flash | **13.410 T** | **1.46%** | 43.6:1 | $0.0503 / $0.4800 | $0.0200 / $0.1800 | Hermes Agent (45.7%) |
| 3 | Z.ai: GLM 5.3 Flash (TEE) | **12.325 T** | **2.07%** | 35.5:1 | $0.0800 / $0.5000 | $0.0459 / $0.0105 | Claude Code (56.0%) |
| 4 | Tencent: Hy4 flash | **12.150 T** | **0.16%** | 133.4:1 | $0.0700 / $0.2810 | $0.0350 / $0.1405 | Hermes Agent (77.6%) |
| 5 | Anthropic: Claude Opus 5.5 | **8.668 T** | **15.03%** | 131.4:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (76.6%) |

### 2. 全平台消费份额前 5 模型

| 排名 | 模型名称 | 全平台消费份额占比 | 7天 Token 消耗 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | Anthropic: Claude Opus 5.5 | **15.03%** | 8.668 T | 131.4:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (76.6%) |
| 2 | Google: Gemini 4 Neon | **8.97%** | 4.015 T | 46.5:1 | $3.0000 / $15.0000 | $1.5000 / $7.5000 | pi (35.1%) |
| 3 | MoonshotAI: Kimi K3.1 Pro | **6.31%** | 4.851 T | 96.1:1 | $0.2530 / $8.1000 | $0.1900 / $8.9276 | Portkey AI (37.7%) |
| 4 | Anthropic: Claude Sonnet 5.5 | **4.88%** | 3.099 T | 59.7:1 | $2.0000 / $10.0000 | $2.0000 / $10.0000 | Claude Code (51.1%) |
| 5 | DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) | **4.73%** | 97.396 T | 81.5:1 | $0.3000 / $1.2000 | $0.0200 / $0.1500 | Hermes Agent (45.7%) |

### 3. 全平台消费份额前 5 厂商

| 排名 | 厂商名称 | 7天全平台消费份额占比 | 7天 Token 消耗总量 | 主力拉动模型 (单模型消费份额) |
|:---:|:---|:---:|:---:|:---|
| 1 | Anthropic | **30.43%** | 17.949 T | Claude Opus 5.5 (15.03%) |
| 2 | Google | **21.38%** | 11.461 T | Gemini 4 Neon (8.97%) |
| 3 | OpenAI | **15.86%** | 18.831 T | GPT-6.2 Astra (2.74%) |
| 4 | DeepSeek (深度求索) | **8.41%** | 116.868 T | DeepSeek V4.1 Flash 1017 (TEE) (4.73%) |
| 5 | 月之暗面 (Moonshot AI) | **7.99%** | 5.845 T | Kimi K3.1 Pro (6.31%) |

---

## 二、 各模型详细指标数据

### 1. Token 使用量前 5 模型指标

#### 1.1 DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) (`deepseek/deepseek-v4.1-flash-20261017`)

- **总消耗 Token**：`97,395,942,493,843` (97.396T Tokens)
- **全平台消费份额占比**：`4.73%`
- **Token 输入/输出**：输入 Prompt `96,215,739,024,831` | 输出 Completion `1,180,203,469,012` | **I/O 比例：`81.52:1`**
- **官方标称单价**：标称输入 `$0.3000/M` | 标称输出 `$1.2000/M` | 缓存读取 `$0.0060/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.7%`，累计 `7.45T` tokens） | 2. **Claude Code**（流量份额 `18.9%`，累计 `3.08T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.2 DeepSeek: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-20260910`)

- **总消耗 Token**：`13,409,686,548,487` (13.410T Tokens)
- **全平台消费份额占比**：`1.46%`
- **Token 输入/输出**：输入 Prompt `13,109,126,149,926` | 输出 Completion `300,560,398,561` | **I/O 比例：`43.62:1`**
- **官方标称单价**：标称输入 `$0.0503/M` | 标称输出 `$0.4800/M` | 缓存读取 `$0.0180/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.7%`，累计 `7.45T` tokens） | 2. **Claude Code**（流量份额 `18.9%`，累计 `3.08T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.3 Z.ai: GLM 5.3 Flash (TEE) (`z-ai/glm-5.3-flash-20260826`)

- **总消耗 Token**：`12,324,714,939,366` (12.325T Tokens)
- **全平台消费份额占比**：`2.07%`
- **Token 输入/输出**：输入 Prompt `11,987,506,965,209` | 输出 Completion `337,207,974,157` | **I/O 比例：`35.55:1`**
- **官方标称单价**：标称输入 `$0.0800/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0120/M`
- **供应商实际最低单价**：实际输入 `$0.0459/M` (Relace) | 实际输出 `$0.0105/M` (OpenInference) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `56.0%`，累计 `6.93T` tokens） | 2. **Hermes Agent**（流量份额 `20.2%`，累计 `2.50T` tokens）
- **优势细分场景**：`data.evaluation`

#### 1.4 Tencent: Hy4 flash (`tencent/hy4-flash-20261116`)

- **总消耗 Token**：`12,150,215,802,317` (12.150T Tokens)
- **全平台消费份额占比**：`0.16%`
- **Token 输入/输出**：输入 Prompt `12,059,795,214,617` | 输出 Completion `90,420,587,700` | **I/O 比例：`133.37:1`**
- **官方标称单价**：标称输入 `$0.0700/M` | 标称输出 `$0.2810/M` | 缓存读取 `$0.0030/M`
- **供应商实际最低单价**：实际输入 `$0.0350/M` (Tencent) | 实际输出 `$0.1405/M` (Tencent) | 活跃供应商端点数：`1` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `77.6%`，累计 `3.20T` tokens） | 2. **Nous Research API**（流量份额 `10.6%`，累计 `437.6B` tokens）

#### 1.5 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **总消耗 Token**：`8,668,233,810,193` (8.668T Tokens)
- **全平台消费份额占比**：`15.03%`
- **Token 输入/输出**：输入 Prompt `8,602,781,593,106` | 输出 Completion `65,452,217,087` | **I/O 比例：`131.44:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `76.6%`，累计 `10.87T` tokens） | 2. **pi**（流量份额 `11.4%`，累计 `1.61T` tokens）
- **优势细分场景**：`assistance.workflow_control`

### 2. 全平台消费份额前 5 模型指标

#### 2.1 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **全平台消费份额占比**：**`15.03%`**
- **总消耗 Token**：`8,668,233,810,193` (8.668T Tokens) | 调用请求数：`70,618,026`
- **Token 输入/输出**：输入 Prompt `8,602,781,593,106` | 输出 Completion `65,452,217,087` | **I/O 比例：`131.44:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `76.6%`，累计 `10.87T` tokens） | 2. **pi**（流量份额 `11.4%`，累计 `1.61T` tokens）
- **优势细分场景**：`assistance.workflow_control`

#### 2.2 Google: Gemini 4 Neon (`google/gemini-4-neon-20261118`)

- **全平台消费份额占比**：**`8.97%`**
- **总消耗 Token**：`4,015,413,925,109` (4.015T Tokens) | 调用请求数：`39,035,473`
- **Token 输入/输出**：输入 Prompt `3,930,929,246,848` | 输出 Completion `84,484,678,261` | **I/O 比例：`46.53:1`**
- **官方标称单价**：标称输入 `$3.0000/M` | 标称输出 `$15.0000/M` | 缓存读取 `$0.1500/M`
- **供应商实际最低单价**：实际输入 `$1.5000/M` (Google AI Studio) | 实际输出 `$7.5000/M` (Google AI Studio) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `35.1%`，累计 `492.5B` tokens） | 2. **Hermes Agent**（流量份额 `20.4%`，累计 `285.9B` tokens）
- **优势细分场景**：`data.visualization`

#### 2.3 MoonshotAI: Kimi K3.1 Pro (`moonshotai/kimi-k3.1-pro-20261023`)

- **全平台消费份额占比**：**`6.31%`**
- **总消耗 Token**：`4,851,015,295,185` (4.851T Tokens) | 调用请求数：`58,021,238`
- **Token 输入/输出**：输入 Prompt `4,801,067,405,316` | 输出 Completion `49,947,889,869` | **I/O 比例：`96.12:1`**
- **官方标称单价**：标称输入 `$0.2530/M` | 标称输出 `$8.1000/M` | 缓存读取 `$0.1800/M`
- **供应商实际最低单价**：实际输入 `$0.1900/M` (Relace) | 实际输出 `$8.9276/M` (Relace) | 活跃供应商端点数：`23` 家
- **偏好应用 (Top 2)**：1. **Portkey AI**（流量份额 `37.7%`，累计 `883.4B` tokens） | 2. **pi**（流量份额 `25.7%`，累计 `602.3B` tokens）
- **优势细分场景**：`software.testing_verification`

#### 2.4 Anthropic: Claude Sonnet 5.5 (`anthropic/claude-sonnet-5.5-20260928`)

- **全平台消费份额占比**：**`4.88%`**
- **总消耗 Token**：`3,099,195,919,530` (3.099T Tokens) | 调用请求数：`69,943,980`
- **Token 输入/输出**：输入 Prompt `3,048,162,271,814` | 输出 Completion `51,033,647,716` | **I/O 比例：`59.73:1`**
- **官方标称单价**：标称输入 `$2.0000/M` | 标称输出 `$10.0000/M` | 缓存读取 `$0.1000/M`
- **供应商实际最低单价**：实际输入 `$2.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$10.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`8` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `51.1%`，累计 `2.21T` tokens） | 2. **pi**（流量份额 `18.0%`，累计 `779.4B` tokens）
- **优势细分场景**：`software.database_sql`

#### 2.5 DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) (`deepseek/deepseek-v4.1-flash-20261017`)

- **全平台消费份额占比**：**`4.73%`**
- **总消耗 Token**：`97,395,942,493,843` (97.396T Tokens) | 调用请求数：`1,295,966,614`
- **Token 输入/输出**：输入 Prompt `96,215,739,024,831` | 输出 Completion `1,180,203,469,012` | **I/O 比例：`81.52:1`**
- **官方标称单价**：标称输入 `$0.3000/M` | 标称输出 `$1.2000/M` | 缓存读取 `$0.0060/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.7%`，累计 `7.45T` tokens） | 2. **Claude Code**（流量份额 `18.9%`，累计 `3.08T` tokens）
- **优势细分场景**：`software.security_assessment`

---

## 三、 全平台任务场景大类与小类分布全景

> [!NOTE]
> **数据统计时间窗口说明**：全平台任务场景大类与小类分布数据来源于 OpenRouter 官方细分任务开销接口（`task-spend`）。根据接口元数据定义，其统计窗口为**过去 30 天滚动消费支出（Rolling 30-Day Window，`windowDays: 30`）**，以全平台各场景所消耗的美元金额为权重统计。该统计平滑了短期偶然波动，真实反映各模型在垂直生产场景与工作流中的中长期落地渗透情况（与周度榜单的 7 天滚动用量形成互补）。

### 1. 宏观大类分布概览

| 宏观大类 | 标识 Key | 全平台支出占比 | 细分小类数量 | 核心特征 |
|:---|:---:|:---:|:---:|:---|
| **Software** | `software` | **39.32%** | 10 个 | 相关业务场景 |
| **Data 数据处理加工** | `data` | **24.39%** | 7 个 | 非结构化数据抽取、格式清洗与转换 |
| **Information** | `information` | **13.18%** | 6 个 | 相关业务场景 |
| **Writing** | `writing` | **6.91%** | 4 个 | 相关业务场景 |
| **Assistance** | `assistance` | **5.99%** | 5 个 | 相关业务场景 |
| **Creative** | `creative` | **5.74%** | 2 个 | 相关业务场景 |
| **Media** | `media` | **4.26%** | 4 个 | 相关业务场景 |
| **Retrieval** | `retrieval` | **0.20%** | 2 个 | 相关业务场景 |

### 2. 全量大类与小类明细表

#### 2.1 Software（全平台支出：39.32%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `software.implementation` | 细分专业场景 | 16.14% | Claude Opus 5.5 (19.4%) |
| `software.debugging` | 细分专业场景 | 7.42% | Claude Opus 5.5 (16.8%) |
| `software.code_review` | 细分专业场景 | 4.39% | Claude Opus 5.5 (20.5%) |
| `software.security_assessment` | 细分专业场景 | 2.85% | DeepSeek V4.1 Flash 1017 (TEE) (21.2%) |
| `software.testing_verification` | 细分专业场景 | 2.77% | Claude Opus 5.5 (21.7%) |
| `software.infrastructure_devops` | 细分专业场景 | 1.94% | Claude Opus 5.5 (20.5%) |
| `software.architecture_requirements_planning` | 细分专业场景 | 1.41% | Claude Opus 5.5 (21.1%) |
| `software.code_explanation_documentation` | 细分专业场景 | 1.40% | Claude Opus 5.5 (22.6%) |
| `software.refactoring_optimization` | 细分专业场景 | 0.88% | Claude Opus 5.5 (23.6%) |
| `software.database_sql` | 细分专业场景 | 0.11% | Claude Sonnet 5.5 (19.7%) |

#### 2.2 Data 数据处理类（全平台支出：24.39%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `data.evaluation` | 细分专业场景 | 8.63% | Claude Opus 5.5 (12.2%) |
| `data.classification_tagging` | 细分专业场景 | 6.77% | jev-1.13-20260917 (6.4%) |
| `data.extraction` | 细分专业场景 | 5.13% | Gemini 4 Neon (8.7%) |
| `data.analysis` | 细分专业场景 | 1.92% | Claude Opus 5.5 (14.6%) |
| `data.transformation` | 细分专业场景 | 1.10% | Claude Opus 5.5 (8.5%) |
| `data.reconciliation_consolidation` | 细分专业场景 | 0.73% | Claude Opus 5.5 (13.6%) |
| `data.visualization` | 细分专业场景 | 0.12% | Claude Opus 5.5 (23.3%) |

#### 2.3 Information（全平台支出：13.18%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `information.context_grounded_qa` | 细分专业场景 | 4.92% | Claude Opus 5.5 (13.1%) |
| `information.research_synthesis` | 细分专业场景 | 3.29% | Claude Opus 5.5 (15.0%) |
| `information.planning_decision_support` | 细分专业场景 | 1.80% | Claude Opus 5.5 (15.2%) |
| `information.factual_qa` | 细分专业场景 | 1.38% | Claude Opus 5.5 (13.5%) |
| `information.math_logic` | 细分专业场景 | 1.10% | Gemini 4 Neon (16.9%) |
| `information.explanation_tutoring` | 细分专业场景 | 0.70% | Claude Opus 5.5 (11.2%) |

#### 2.4 Writing（全平台支出：6.91%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `writing.drafting` | 细分专业场景 | 4.33% | Claude Opus 5.5 (12.8%) |
| `writing.rewriting_editing` | 细分专业场景 | 1.48% | Claude Opus 5.5 (16.6%) |
| `writing.summarization` | 细分专业场景 | 0.67% | Claude Opus 5.5 (9.4%) |
| `writing.translation_localization` | 细分专业场景 | 0.43% | Claude Opus 5.5 (7.6%) |

#### 2.5 Assistance（全平台支出：5.99%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `assistance.service_issue_resolution` | 细分专业场景 | 1.97% | Claude Opus 5.5 (11.7%) |
| `assistance.transactional_assistance` | 细分专业场景 | 1.63% | Claude Opus 5.5 (18.7%) |
| `assistance.workflow_control` | 细分专业场景 | 1.53% | Claude Opus 5.5 (29.4%) |
| `assistance.casual_conversation` | 细分专业场景 | 0.55% | Claude Opus 5.5 (19.1%) |
| `assistance.advice_coaching` | 细分专业场景 | 0.32% | Claude Opus 5.5 (11.0%) |

#### 2.6 Creative（全平台支出：5.74%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `creative.interactive_roleplay` | 细分专业场景 | 4.78% | Gemini 4 Argon (10.3%) |
| `creative.creative_writing` | 细分专业场景 | 0.96% | Claude Opus 5.5 (8.5%) |

#### 2.7 Media（全平台支出：4.26%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `media.image_generation_editing` | 细分专业场景 | 2.58% | Nano Banana 2 (Gemini 3.1 Flash Image) (22.1%) |
| `media.video_generation` | 细分专业场景 | 1.23% | seedance-2.5-20260807 (17.5%) |
| `media.speech_transcription` | 细分专业场景 | 0.30% | mai-transcribe-2-20260903 (29.6%) |
| `media.speech_synthesis` | 细分专业场景 | 0.15% | eleven-v4-20260930 (22.3%) |

#### 2.8 Retrieval（全平台支出：0.20%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `retrieval.reranking` | 细分专业场景 | 0.12% | Mistral Nemo (17.4%) |
| `retrieval.embedding` | 细分专业场景 | 0.08% | text-embedding-3-large (18.9%) |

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

