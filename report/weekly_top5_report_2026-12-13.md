# weekly_top5_report_2026-12-13

- **统计周期**：`2026-12-07` 至 `2026-12-13`（连续完整 7 天）  
- **数据生成时间**：`2026-12-14 00:31:09`  

---

## 一、 核心榜单数据（榜单与首选应用）

### 1. Token 物理使用量前 5 模型

| 排名 | 模型名称 | 7天 Token 消耗 | 全平台消费份额占比 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) | **79.351 T** | **4.14%** | 78.0:1 | $0.3000 / $1.2000 | $0.0200 / $0.1500 | Hermes Agent (44.4%) |
| 2 | Meta: Muse Ember 1.1 (free) | **14.483 T** | **N/A** | 9.0:1 | $0.0000 / $0.0000 | $0.0000 / $0.0000 | Kilo Code (39.8%) |
| 3 | Z.ai: GLM 5.3 Flash (TEE) | **14.374 T** | **1.93%** | 45.8:1 | $0.0800 / $0.5000 | $0.0459 / $0.0105 | Claude Code (57.1%) |
| 4 | DeepSeek: DeepSeek V4.1 Flash | **12.631 T** | **1.19%** | 43.2:1 | $0.0498 / $0.1992 | $0.0200 / $0.1800 | Hermes Agent (44.4%) |
| 5 | Anthropic: Claude Opus 5.5 | **11.852 T** | **16.54%** | 152.0:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (79.2%) |

### 2. 全平台消费份额前 5 模型

| 排名 | 模型名称 | 全平台消费份额占比 | 7天 Token 消耗 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | Anthropic: Claude Opus 5.5 | **16.54%** | 11.852 T | 152.0:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (79.2%) |
| 2 | MoonshotAI: Kimi K3.1 Pro | **12.77%** | 8.431 T | 49.9:1 | $0.2530 / $8.1000 | $0.1900 / $8.9276 | Portkey AI (36.5%) |
| 3 | Anthropic: Claude Fable 5.2 | **6.31%** | 1.892 T | 82.7:1 | $8.0000 / $40.0000 | $8.0000 / $40.0000 | Claude Code (85.8%) |
| 4 | Google: Gemini 4 Neon | **5.35%** | 3.358 T | 59.7:1 | $3.0000 / $15.0000 | $1.5000 / $7.5000 | pi (35.9%) |
| 5 | Anthropic: Claude Sonnet 5.5 | **4.63%** | 3.259 T | 62.8:1 | $2.0000 / $10.0000 | $2.0000 / $10.0000 | Claude Code (50.9%) |

### 3. 全平台消费份额前 5 厂商

| 排名 | 厂商名称 | 7天全平台消费份额占比 | 7天 Token 消耗总量 | 主力拉动模型 (单模型消费份额) |
|:---:|:---|:---:|:---:|:---|
| 1 | Anthropic | **33.49%** | 21.999 T | Claude Opus 5.5 (16.54%) |
| 2 | Google | **16.50%** | 11.056 T | Gemini 4 Neon (5.35%) |
| 3 | 月之暗面 (Moonshot AI) | **13.94%** | 9.267 T | Kimi K3.1 Pro (12.77%) |
| 4 | OpenAI | **13.63%** | 18.637 T | GPT-6.2 Sol (2.31%) |
| 5 | DeepSeek (深度求索) | **7.11%** | 97.386 T | DeepSeek V4.1 Flash 1017 (TEE) (4.14%) |

---

## 二、 各模型详细指标数据

### 1. Token 使用量前 5 模型指标

#### 1.1 DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) (`deepseek/deepseek-v4.1-flash-20261017`)

- **总消耗 Token**：`79,350,853,614,395` (79.351T Tokens)
- **全平台消费份额占比**：`4.14%`
- **Token 输入/输出**：输入 Prompt `78,346,966,008,875` | 输出 Completion `1,003,887,605,520` | **I/O 比例：`78.04:1`**
- **官方标称单价**：标称输入 `$0.3000/M` | 标称输出 `$1.2000/M` | 缓存读取 `$0.0060/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.4%`，累计 `6.76T` tokens） | 2. **pi**（流量份额 `19.3%`，累计 `2.94T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.2 Meta: Muse Ember 1.1 (free) (`meta/muse-ember-1.1-20261208:free`)

- **总消耗 Token**：`14,482,527,825,930` (14.483T Tokens)
- **Token 输入/输出**：输入 Prompt `13,034,275,043,337` | 输出 Completion `1,448,252,782,593` | **I/O 比例：`9.00:1`**
- **官方标称单价**：标称输入 `$0.0000/M` | 标称输出 `$0.0000/M` | 缓存读取 `$0.0000/M`
- **供应商实际最低单价**：实际输入 `$0.0000/M` (Google) | 实际输出 `$0.0000/M` (Google) | 活跃供应商端点数：`1` 家
- **偏好应用 (Top 2)**：1. **Kilo Code**（流量份额 `39.8%`，累计 `1.35T` tokens） | 2. **Claude Code**（流量份额 `17.1%`，累计 `582.4B` tokens）

#### 1.3 Z.ai: GLM 5.3 Flash (TEE) (`z-ai/glm-5.3-flash-20260826`)

- **总消耗 Token**：`14,373,860,219,136` (14.374T Tokens)
- **全平台消费份额占比**：`1.93%`
- **Token 输入/输出**：输入 Prompt `14,066,495,533,427` | 输出 Completion `307,364,685,709` | **I/O 比例：`45.76:1`**
- **官方标称单价**：标称输入 `$0.0800/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0120/M`
- **供应商实际最低单价**：实际输入 `$0.0459/M` (Relace) | 实际输出 `$0.0105/M` (OpenInference) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `57.1%`，累计 `6.85T` tokens） | 2. **Hermes Agent**（流量份额 `19.7%`，累计 `2.37T` tokens）
- **优势细分场景**：`data.evaluation`

#### 1.4 DeepSeek: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-20260910`)

- **总消耗 Token**：`12,630,684,771,572` (12.631T Tokens)
- **全平台消费份额占比**：`1.19%`
- **Token 输入/输出**：输入 Prompt `12,345,126,756,189` | 输出 Completion `285,558,015,383` | **I/O 比例：`43.23:1`**
- **官方标称单价**：标称输入 `$0.0498/M` | 标称输出 `$0.1992/M` | 缓存读取 `$0.0010/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.4%`，累计 `6.76T` tokens） | 2. **pi**（流量份额 `19.3%`，累计 `2.94T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.5 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **总消耗 Token**：`11,851,871,806,274` (11.852T Tokens)
- **全平台消费份额占比**：`16.54%`
- **Token 输入/输出**：输入 Prompt `11,774,399,484,756` | 输出 Completion `77,472,321,518` | **I/O 比例：`151.98:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `79.2%`，累计 `13.93T` tokens） | 2. **pi**（流量份额 `11.5%`，累计 `2.01T` tokens）
- **优势细分场景**：`assistance.workflow_control`

### 2. 全平台消费份额前 5 模型指标

#### 2.1 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **全平台消费份额占比**：**`16.54%`**
- **总消耗 Token**：`11,851,871,806,274` (11.852T Tokens) | 调用请求数：`95,161,628`
- **Token 输入/输出**：输入 Prompt `11,774,399,484,756` | 输出 Completion `77,472,321,518` | **I/O 比例：`151.98:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `79.2%`，累计 `13.93T` tokens） | 2. **pi**（流量份额 `11.5%`，累计 `2.01T` tokens）
- **优势细分场景**：`assistance.workflow_control`

#### 2.2 MoonshotAI: Kimi K3.1 Pro (`moonshotai/kimi-k3.1-pro-20261023`)

- **全平台消费份额占比**：**`12.77%`**
- **总消耗 Token**：`8,430,838,210,043` (8.431T Tokens) | 调用请求数：`133,913,657`
- **Token 输入/输出**：输入 Prompt `8,265,205,051,170` | 输出 Completion `165,633,158,873` | **I/O 比例：`49.90:1`**
- **官方标称单价**：标称输入 `$0.2530/M` | 标称输出 `$8.1000/M` | 缓存读取 `$0.1800/M`
- **供应商实际最低单价**：实际输入 `$0.1900/M` (Relace) | 实际输出 `$8.9276/M` (Relace) | 活跃供应商端点数：`23` 家
- **偏好应用 (Top 2)**：1. **Portkey AI**（流量份额 `36.5%`，累计 `864.2B` tokens） | 2. **pi**（流量份额 `27.2%`，累计 `642.9B` tokens）
- **优势细分场景**：`information.math_logic`

#### 2.3 Anthropic: Claude Fable 5.2 (`anthropic/claude-fable-5.2-20261109`)

- **全平台消费份额占比**：**`6.31%`**
- **总消耗 Token**：`1,891,677,790,177` (1.892T Tokens) | 调用请求数：`13,912,993`
- **Token 输入/输出**：输入 Prompt `1,869,066,677,683` | 输出 Completion `22,611,112,494` | **I/O 比例：`82.66:1`**
- **官方标称单价**：标称输入 `$8.0000/M` | 标称输出 `$40.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$8.0000/M` (Anthropic, Azure 等) | 实际输出 `$40.0000/M` (Anthropic, Azure 等) | 活跃供应商端点数：`4` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `85.8%`，累计 `2.47T` tokens） | 2. **Hermes Agent**（流量份额 `5.5%`，累计 `159.6B` tokens）
- **优势细分场景**：`software.code_explanation_documentation`

#### 2.4 Google: Gemini 4 Neon (`google/gemini-4-neon-20261118`)

- **全平台消费份额占比**：**`5.35%`**
- **总消耗 Token**：`3,358,095,461,660` (3.358T Tokens) | 调用请求数：`35,846,627`
- **Token 输入/输出**：输入 Prompt `3,302,803,890,621` | 输出 Completion `55,291,571,039` | **I/O 比例：`59.73:1`**
- **官方标称单价**：标称输入 `$3.0000/M` | 标称输出 `$15.0000/M` | 缓存读取 `$0.1500/M`
- **供应商实际最低单价**：实际输入 `$1.5000/M` (Google AI Studio) | 实际输出 `$7.5000/M` (Google AI Studio) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `35.9%`，累计 `845.7B` tokens） | 2. **Hermes Agent**（流量份额 `20.4%`，累计 `480.1B` tokens）
- **优势细分场景**：`data.visualization`

#### 2.5 Anthropic: Claude Sonnet 5.5 (`anthropic/claude-sonnet-5.5-20260928`)

- **全平台消费份额占比**：**`4.63%`**
- **总消耗 Token**：`3,259,431,022,158` (3.259T Tokens) | 调用请求数：`67,556,927`
- **Token 输入/输出**：输入 Prompt `3,208,325,766,444` | 输出 Completion `51,105,255,714` | **I/O 比例：`62.78:1`**
- **官方标称单价**：标称输入 `$2.0000/M` | 标称输出 `$10.0000/M` | 缓存读取 `$0.1000/M`
- **供应商实际最低单价**：实际输入 `$2.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$10.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`8` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `50.9%`，累计 `2.45T` tokens） | 2. **pi**（流量份额 `21.8%`，累计 `1.05T` tokens）
- **优势细分场景**：`data.visualization`

---

## 三、 全平台任务场景大类与小类分布全景

> [!NOTE]
> **数据统计时间窗口说明**：全平台任务场景大类与小类分布数据来源于 OpenRouter 官方细分任务开销接口（`task-spend`）。根据接口元数据定义，其统计窗口为**过去 30 天滚动消费支出（Rolling 30-Day Window，`windowDays: 30`）**，以全平台各场景所消耗的美元金额为权重统计。该统计平滑了短期偶然波动，真实反映各模型在垂直生产场景与工作流中的中长期落地渗透情况（与周度榜单的 7 天滚动用量形成互补）。

### 1. 宏观大类分布概览

| 宏观大类 | 标识 Key | 全平台支出占比 | 细分小类数量 | 核心特征 |
|:---|:---:|:---:|:---:|:---|
| **Software** | `software` | **39.35%** | 10 个 | 相关业务场景 |
| **Data 数据处理加工** | `data` | **24.57%** | 7 个 | 非结构化数据抽取、格式清洗与转换 |
| **Information** | `information` | **13.38%** | 6 个 | 相关业务场景 |
| **Writing** | `writing` | **6.73%** | 4 个 | 相关业务场景 |
| **Assistance** | `assistance` | **5.94%** | 5 个 | 相关业务场景 |
| **Creative** | `creative` | **5.62%** | 2 个 | 相关业务场景 |
| **Media** | `media` | **4.24%** | 4 个 | 相关业务场景 |
| **Retrieval** | `retrieval` | **0.18%** | 2 个 | 相关业务场景 |

### 2. 全量大类与小类明细表

#### 2.1 Software（全平台支出：39.35%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `software.implementation` | 细分专业场景 | 16.33% | Claude Opus 5.5 (18.9%) |
| `software.debugging` | 细分专业场景 | 7.51% | Claude Opus 5.5 (18.7%) |
| `software.code_review` | 细分专业场景 | 4.23% | Claude Opus 5.5 (22.5%) |
| `software.testing_verification` | 细分专业场景 | 2.95% | Claude Opus 5.5 (26.5%) |
| `software.security_assessment` | 细分专业场景 | 2.91% | DeepSeek V4.1 Flash 1017 (TEE) (19.5%) |
| `software.infrastructure_devops` | 细分专业场景 | 1.84% | Claude Opus 5.5 (20.7%) |
| `software.architecture_requirements_planning` | 细分专业场景 | 1.34% | Claude Opus 5.5 (22.4%) |
| `software.code_explanation_documentation` | 细分专业场景 | 1.29% | Claude Opus 5.5 (23.7%) |
| `software.refactoring_optimization` | 细分专业场景 | 0.84% | Claude Opus 5.5 (23.5%) |
| `software.database_sql` | 细分专业场景 | 0.11% | Claude Sonnet 5.5 (15.9%) |

#### 2.2 Data 数据处理类（全平台支出：24.57%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `data.evaluation` | 细分专业场景 | 9.70% | Kimi K3.1 Pro (13.0%) |
| `data.classification_tagging` | 细分专业场景 | 6.11% | jev-1.13-20260917 (6.6%) |
| `data.extraction` | 细分专业场景 | 4.84% | Gemini 4 Neon (8.7%) |
| `data.analysis` | 细分专业场景 | 2.06% | Claude Opus 5.5 (18.7%) |
| `data.transformation` | 细分专业场景 | 1.01% | Claude Opus 5.5 (10.0%) |
| `data.reconciliation_consolidation` | 细分专业场景 | 0.73% | Claude Opus 5.5 (18.8%) |
| `data.visualization` | 细分专业场景 | 0.11% | Claude Sonnet 5.5 (20.0%) |

#### 2.3 Information（全平台支出：13.38%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `information.context_grounded_qa` | 细分专业场景 | 4.60% | Claude Opus 5.5 (15.6%) |
| `information.research_synthesis` | 细分专业场景 | 3.66% | Claude Opus 5.5 (16.0%) |
| `information.planning_decision_support` | 细分专业场景 | 1.78% | Claude Opus 5.5 (17.5%) |
| `information.factual_qa` | 细分专业场景 | 1.54% | Claude Opus 5.5 (12.4%) |
| `information.math_logic` | 细分专业场景 | 1.07% | Kimi K3.1 Pro (20.9%) |
| `information.explanation_tutoring` | 细分专业场景 | 0.73% | Kimi K3.1 Pro (12.6%) |

#### 2.4 Writing（全平台支出：6.73%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `writing.drafting` | 细分专业场景 | 4.21% | Claude Opus 5.5 (12.2%) |
| `writing.rewriting_editing` | 细分专业场景 | 1.33% | Claude Opus 5.5 (16.9%) |
| `writing.summarization` | 细分专业场景 | 0.73% | Kimi K3.1 Pro (17.2%) |
| `writing.translation_localization` | 细分专业场景 | 0.45% | Claude Opus 5.5 (7.4%) |

#### 2.5 Assistance（全平台支出：5.94%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `assistance.service_issue_resolution` | 细分专业场景 | 1.86% | Claude Opus 5.5 (13.0%) |
| `assistance.transactional_assistance` | 细分专业场景 | 1.80% | Claude Opus 5.5 (27.8%) |
| `assistance.workflow_control` | 细分专业场景 | 1.44% | Claude Opus 5.5 (30.5%) |
| `assistance.casual_conversation` | 细分专业场景 | 0.53% | Claude Opus 5.5 (17.7%) |
| `assistance.advice_coaching` | 细分专业场景 | 0.31% | Claude Opus 5.5 (10.8%) |

#### 2.6 Creative（全平台支出：5.62%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `creative.interactive_roleplay` | 细分专业场景 | 4.66% | Gemini 4 Argon (10.5%) |
| `creative.creative_writing` | 细分专业场景 | 0.96% | Claude Opus 5.5 (10.0%) |

#### 2.7 Media（全平台支出：4.24%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `media.image_generation_editing` | 细分专业场景 | 2.54% | Nano Banana 2 (Gemini 3.1 Flash Image) (21.7%) |
| `media.video_generation` | 细分专业场景 | 1.23% | seedance-2.5-20260807 (16.3%) |
| `media.speech_transcription` | 细分专业场景 | 0.33% | Gemini 4 Argon (23.2%) |
| `media.speech_synthesis` | 细分专业场景 | 0.13% | eleven-v4-20260930 (21.1%) |

#### 2.8 Retrieval（全平台支出：0.18%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `retrieval.reranking` | 细分专业场景 | 0.11% | Mistral Nemo (20.1%) |
| `retrieval.embedding` | 细分专业场景 | 0.07% | text-embedding-3-large (25.9%) |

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

