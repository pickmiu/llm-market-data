# weekly_top5_report_2026-12-20

- **统计周期**：`2026-12-14` 至 `2026-12-20`（连续完整 7 天）  
- **数据生成时间**：`2026-12-21 00:30:55`  

---

## 一、 核心榜单数据（榜单与首选应用）

### 1. Token 物理使用量前 5 模型

| 排名 | 模型名称 | 7天 Token 消耗 | 全平台消费份额占比 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) | **110.258 T** | **4.48%** | 87.3:1 | $0.5500 / $1.4000 | $0.0200 / $0.1800 | Hermes Agent (44.7%) |
| 2 | DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) | **50.759 T** | **3.58%** | 67.3:1 | $0.3000 / $1.2000 | $0.0200 / $0.1500 | Hermes Agent (44.7%) |
| 3 | Meta: Muse Ember 1.1 | **13.241 T** | **0.09%** | 21.5:1 | $0.0700 / $0.3500 | $0.0700 / $0.3500 | pi (23.0%) |
| 4 | DeepSeek: DeepSeek V4.1 Flash | **11.629 T** | **1.53%** | 38.2:1 | $0.0500 / $0.4800 | $0.0200 / $0.1800 | Hermes Agent (44.7%) |
| 5 | Meta: Muse Ember 1.1 | **9.551 T** | **N/A** | 9.0:1 | $0.0700 / $0.3500 | $0.0000 / $0.0000 | Kilo Code (43.6%) |

### 2. 全平台消费份额前 5 模型

| 排名 | 模型名称 | 全平台消费份额占比 | 7天 Token 消耗 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | Anthropic: Claude Opus 5.5 | **14.03%** | 8.909 T | 137.0:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (78.8%) |
| 2 | MoonshotAI: Kimi K3.1 Pro | **6.09%** | 4.821 T | 77.8:1 | $0.2070 / $8.1000 | $0.1900 / $8.9276 | Portkey AI (38.1%) |
| 3 | Anthropic: Claude Fable 5.2 | **5.82%** | 1.415 T | 76.9:1 | $8.0000 / $40.0000 | $8.0000 / $40.0000 | Claude Code (87.2%) |
| 4 | Google: Gemini 4 Neon | **5.51%** | 3.340 T | 65.8:1 | $3.0000 / $15.0000 | $1.5000 / $7.5000 | pi (35.9%) |
| 5 | Anthropic: Claude Sonnet 5.5 | **5.31%** | 3.316 T | 57.6:1 | $2.0000 / $10.0000 | $2.0000 / $10.0000 | Claude Code (50.2%) |

### 3. 全平台消费份额前 5 厂商

| 排名 | 厂商名称 | 7天全平台消费份额占比 | 7天 Token 消耗总量 | 主力拉动模型 (单模型消费份额) |
|:---:|:---|:---:|:---:|:---|
| 1 | Anthropic | **29.81%** | 17.876 T | Claude Opus 5.5 (14.03%) |
| 2 | OpenAI | **18.33%** | 20.148 T | GPT-6.3 Astra (4.66%) |
| 3 | Google | **16.59%** | 10.187 T | Gemini 4 Neon (5.51%) |
| 4 | DeepSeek (深度求索) | **11.48%** | 177.947 T | DeepSeek V4.1 Flash 1214 (TEE) (4.48%) |
| 5 | 智谱 AI (Z.ai) | **8.58%** | 15.999 T | GLM 5.4 (4.60%) |

---

## 二、 各模型详细指标数据

### 1. Token 使用量前 5 模型指标

#### 1.1 DeepSeek: DeepSeek V4.1 Flash 1214 (TEE) (`deepseek/deepseek-v4.1-flash-20261214`)

- **总消耗 Token**：`110,257,707,221,263` (110.258T Tokens)
- **全平台消费份额占比**：`4.48%`
- **Token 输入/输出**：输入 Prompt `109,009,034,681,199` | 输出 Completion `1,248,672,540,064` | **I/O 比例：`87.30:1`**
- **官方标称单价**：标称输入 `$0.5500/M` | 标称输出 `$1.4000/M` | 缓存读取 `$0.0770/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.7%`，累计 `6.19T` tokens） | 2. **pi**（流量份额 `20.4%`，累计 `2.82T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.2 DeepSeek: DeepSeek V4.1 Flash 1017 (TEE) (`deepseek/deepseek-v4.1-flash-20261017`)

- **总消耗 Token**：`50,758,517,767,826` (50.759T Tokens)
- **全平台消费份额占比**：`3.58%`
- **Token 输入/输出**：输入 Prompt `50,015,337,542,828` | 输出 Completion `743,180,224,998` | **I/O 比例：`67.30:1`**
- **官方标称单价**：标称输入 `$0.3000/M` | 标称输出 `$1.2000/M` | 缓存读取 `$0.0060/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.7%`，累计 `6.19T` tokens） | 2. **pi**（流量份额 `20.4%`，累计 `2.82T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.3 Meta: Muse Ember 1.1 (`meta/muse-ember-1.1-20261208`)

- **总消耗 Token**：`13,240,575,839,603` (13.241T Tokens)
- **全平台消费份额占比**：`0.09%`
- **Token 输入/输出**：输入 Prompt `12,653,012,292,905` | 输出 Completion `587,563,546,698` | **I/O 比例：`21.53:1`**
- **官方标称单价**：标称输入 `$0.0700/M` | 标称输出 `$0.3500/M` | 缓存读取 `$0.0020/M`
- **供应商实际最低单价**：实际输入 `$0.0700/M` (Google, Meta) | 实际输出 `$0.3500/M` (Google, Meta) | 活跃供应商端点数：`2` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `23.0%`，累计 `78.6B` tokens） | 2. **GDevelop**（流量份额 `22.3%`，累计 `76.3B` tokens）

#### 1.4 DeepSeek: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-20260910`)

- **总消耗 Token**：`11,629,443,795,946` (11.629T Tokens)
- **全平台消费份额占比**：`1.53%`
- **Token 输入/输出**：输入 Prompt `11,332,702,511,586` | 输出 Completion `296,741,284,360` | **I/O 比例：`38.19:1`**
- **官方标称单价**：标称输入 `$0.0500/M` | 标称输出 `$0.4800/M` | 缓存读取 `$0.0180/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `44.7%`，累计 `6.19T` tokens） | 2. **pi**（流量份额 `20.4%`，累计 `2.82T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.5 Meta: Muse Ember 1.1 (`meta/muse-ember-1.1-20261208:free`)

- **总消耗 Token**：`9,551,142,151,712` (9.551T Tokens)
- **Token 输入/输出**：输入 Prompt `8,596,027,936,540` | 输出 Completion `955,114,215,172` | **I/O 比例：`9.00:1`**
- **官方标称单价**：标称输入 `$0.0700/M` | 标称输出 `$0.3500/M` | 缓存读取 `$0.0020/M`
- **供应商实际最低单价**：实际输入 `$0.0000/M` (Google) | 实际输出 `$0.0000/M` (Google) | 活跃供应商端点数：`1` 家
- **偏好应用 (Top 2)**：1. **Kilo Code**（流量份额 `43.6%`，累计 `2.47T` tokens） | 2. **Claude Code**（流量份额 `16.4%`，累计 `929.8B` tokens）

### 2. 全平台消费份额前 5 模型指标

#### 2.1 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **全平台消费份额占比**：**`14.03%`**
- **总消耗 Token**：`8,908,772,781,668` (8.909T Tokens) | 调用请求数：`76,978,472`
- **Token 输入/输出**：输入 Prompt `8,844,203,169,890` | 输出 Completion `64,569,611,778` | **I/O 比例：`136.97:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `78.8%`，累计 `14.14T` tokens） | 2. **pi**（流量份额 `12.1%`，累计 `2.18T` tokens）
- **优势细分场景**：`assistance.workflow_control`

#### 2.2 MoonshotAI: Kimi K3.1 Pro (`moonshotai/kimi-k3.1-pro-20261023`)

- **全平台消费份额占比**：**`6.09%`**
- **总消耗 Token**：`4,820,544,311,722` (4.821T Tokens) | 调用请求数：`68,630,838`
- **Token 输入/输出**：输入 Prompt `4,759,399,115,001` | 输出 Completion `61,145,196,721` | **I/O 比例：`77.84:1`**
- **官方标称单价**：标称输入 `$0.2070/M` | 标称输出 `$8.1000/M` | 缓存读取 `$0.1550/M`
- **供应商实际最低单价**：实际输入 `$0.1900/M` (Relace) | 实际输出 `$8.9276/M` (Relace) | 活跃供应商端点数：`23` 家
- **偏好应用 (Top 2)**：1. **Portkey AI**（流量份额 `38.1%`，累计 `848.9B` tokens） | 2. **pi**（流量份额 `26.4%`，累计 `588.6B` tokens）
- **优势细分场景**：`information.math_logic`

#### 2.3 Anthropic: Claude Fable 5.2 (`anthropic/claude-fable-5.2-20261109`)

- **全平台消费份额占比**：**`5.82%`**
- **总消耗 Token**：`1,415,087,914,541` (1.415T Tokens) | 调用请求数：`9,823,991`
- **Token 输入/输出**：输入 Prompt `1,396,920,808,568` | 输出 Completion `18,167,105,973` | **I/O 比例：`76.89:1`**
- **官方标称单价**：标称输入 `$8.0000/M` | 标称输出 `$40.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$8.0000/M` (Anthropic, Azure 等) | 实际输出 `$40.0000/M` (Anthropic, Azure 等) | 活跃供应商端点数：`4` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `87.2%`，累计 `2.93T` tokens） | 2. **pi**（流量份额 `4.9%`，累计 `165.2B` tokens）
- **优势细分场景**：`software.refactoring_optimization`

#### 2.4 Google: Gemini 4 Neon (`google/gemini-4-neon-20261118`)

- **全平台消费份额占比**：**`5.51%`**
- **总消耗 Token**：`3,339,868,322,443` (3.340T Tokens) | 调用请求数：`29,378,963`
- **Token 输入/输出**：输入 Prompt `3,289,903,732,149` | 输出 Completion `49,964,590,294` | **I/O 比例：`65.84:1`**
- **官方标称单价**：标称输入 `$3.0000/M` | 标称输出 `$15.0000/M` | 缓存读取 `$0.1500/M`
- **供应商实际最低单价**：实际输入 `$1.5000/M` (Google AI Studio) | 实际输出 `$7.5000/M` (Google AI Studio) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `35.9%`，累计 `1.13T` tokens） | 2. **Hermes Agent**（流量份额 `20.8%`，累计 `656.6B` tokens）
- **优势细分场景**：`data.visualization`

#### 2.5 Anthropic: Claude Sonnet 5.5 (`anthropic/claude-sonnet-5.5-20260928`)

- **全平台消费份额占比**：**`5.31%`**
- **总消耗 Token**：`3,315,642,837,057` (3.316T Tokens) | 调用请求数：`70,056,286`
- **Token 输入/输出**：输入 Prompt `3,259,085,055,990` | 输出 Completion `56,557,781,067` | **I/O 比例：`57.62:1`**
- **官方标称单价**：标称输入 `$2.0000/M` | 标称输出 `$10.0000/M` | 缓存读取 `$0.1000/M`
- **供应商实际最低单价**：实际输入 `$2.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$10.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`8` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `50.2%`，累计 `2.53T` tokens） | 2. **pi**（流量份额 `24.4%`，累计 `1.23T` tokens）
- **优势细分场景**：`data.visualization`

---

## 三、 全平台任务场景大类与小类分布全景

> [!NOTE]
> **数据统计时间窗口说明**：全平台任务场景大类与小类分布数据来源于 OpenRouter 官方细分任务开销接口（`task-spend`）。根据接口元数据定义，其统计窗口为**过去 30 天滚动消费支出（Rolling 30-Day Window，`windowDays: 30`）**，以全平台各场景所消耗的美元金额为权重统计。该统计平滑了短期偶然波动，真实反映各模型在垂直生产场景与工作流中的中长期落地渗透情况（与周度榜单的 7 天滚动用量形成互补）。

### 1. 宏观大类分布概览

| 宏观大类 | 标识 Key | 全平台支出占比 | 细分小类数量 | 核心特征 |
|:---|:---:|:---:|:---:|:---|
| **Software** | `software` | **39.49%** | 10 个 | 相关业务场景 |
| **Data 数据处理加工** | `data` | **25.23%** | 7 个 | 非结构化数据抽取、格式清洗与转换 |
| **Information** | `information` | **12.59%** | 6 个 | 相关业务场景 |
| **Writing** | `writing` | **6.64%** | 4 个 | 相关业务场景 |
| **Assistance** | `assistance` | **6.12%** | 5 个 | 相关业务场景 |
| **Creative** | `creative` | **5.55%** | 2 个 | 相关业务场景 |
| **Media** | `media` | **4.22%** | 4 个 | 相关业务场景 |
| **Retrieval** | `retrieval` | **0.17%** | 2 个 | 相关业务场景 |

### 2. 全量大类与小类明细表

#### 2.1 Software（全平台支出：39.49%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `software.implementation` | 细分专业场景 | 16.76% | Claude Opus 5.5 (17.8%) |
| `software.debugging` | 细分专业场景 | 7.41% | Claude Opus 5.5 (17.9%) |
| `software.code_review` | 细分专业场景 | 4.24% | Claude Opus 5.5 (21.7%) |
| `software.testing_verification` | 细分专业场景 | 3.06% | Claude Opus 5.5 (26.4%) |
| `software.security_assessment` | 细分专业场景 | 2.72% | DeepSeek V4.1 Flash 1017 (TEE) (17.9%) |
| `software.infrastructure_devops` | 细分专业场景 | 1.78% | Claude Opus 5.5 (19.3%) |
| `software.architecture_requirements_planning` | 细分专业场景 | 1.36% | Claude Opus 5.5 (23.6%) |
| `software.code_explanation_documentation` | 细分专业场景 | 1.21% | Claude Opus 5.5 (25.5%) |
| `software.refactoring_optimization` | 细分专业场景 | 0.81% | Claude Opus 5.5 (23.1%) |
| `software.database_sql` | 细分专业场景 | 0.13% | Claude Sonnet 5.5 (14.9%) |

#### 2.2 Data 数据处理类（全平台支出：25.23%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `data.evaluation` | 细分专业场景 | 10.78% | Claude Opus 5.5 (13.2%) |
| `data.classification_tagging` | 细分专业场景 | 5.70% | jev-1.13-20260917 (7.6%) |
| `data.extraction` | 细分专业场景 | 4.64% | Claude Opus 5.5 (8.6%) |
| `data.analysis` | 细分专业场景 | 2.22% | Claude Opus 5.5 (18.2%) |
| `data.transformation` | 细分专业场景 | 1.04% | Claude Opus 5.5 (9.6%) |
| `data.reconciliation_consolidation` | 细分专业场景 | 0.73% | Claude Opus 5.5 (17.9%) |
| `data.visualization` | 细分专业场景 | 0.10% | Claude Opus 5.5 (19.6%) |

#### 2.3 Information（全平台支出：12.59%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `information.context_grounded_qa` | 细分专业场景 | 4.09% | Claude Opus 5.5 (16.0%) |
| `information.research_synthesis` | 细分专业场景 | 3.54% | Claude Opus 5.5 (16.7%) |
| `information.planning_decision_support` | 细分专业场景 | 1.75% | Claude Opus 5.5 (17.9%) |
| `information.factual_qa` | 细分专业场景 | 1.46% | Claude Opus 5.5 (11.4%) |
| `information.math_logic` | 细分专业场景 | 1.02% | Kimi K3.1 Pro (20.0%) |
| `information.explanation_tutoring` | 细分专业场景 | 0.73% | Claude Opus 5.5 (15.6%) |

#### 2.4 Writing（全平台支出：6.64%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `writing.drafting` | 细分专业场景 | 4.12% | Claude Opus 5.5 (12.2%) |
| `writing.rewriting_editing` | 细分专业场景 | 1.27% | Claude Opus 5.5 (17.7%) |
| `writing.summarization` | 细分专业场景 | 0.82% | Kimi K3.1 Pro (19.0%) |
| `writing.translation_localization` | 细分专业场景 | 0.43% | Claude Opus 5.5 (7.1%) |

#### 2.5 Assistance（全平台支出：6.12%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `assistance.transactional_assistance` | 细分专业场景 | 2.05% | Claude Opus 5.5 (27.8%) |
| `assistance.service_issue_resolution` | 细分专业场景 | 1.81% | Claude Opus 5.5 (11.9%) |
| `assistance.workflow_control` | 细分专业场景 | 1.45% | Claude Opus 5.5 (28.8%) |
| `assistance.casual_conversation` | 细分专业场景 | 0.50% | Claude Opus 5.5 (19.8%) |
| `assistance.advice_coaching` | 细分专业场景 | 0.32% | Claude Opus 5.5 (12.8%) |

#### 2.6 Creative（全平台支出：5.55%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `creative.interactive_roleplay` | 细分专业场景 | 4.62% | Gemini 3.8 Flash (10.8%) |
| `creative.creative_writing` | 细分专业场景 | 0.94% | Claude Opus 5.5 (9.9%) |

#### 2.7 Media（全平台支出：4.22%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `media.image_generation_editing` | 细分专业场景 | 2.51% | Nano Banana 2 (Gemini 3.1 Flash Image) (22.0%) |
| `media.video_generation` | 细分专业场景 | 1.26% | seedance-2.5-20260807 (15.0%) |
| `media.speech_transcription` | 细分专业场景 | 0.31% | Gemini 4 Argon (20.5%) |
| `media.speech_synthesis` | 细分专业场景 | 0.13% | eleven-v4-20260930 (18.3%) |

#### 2.8 Retrieval（全平台支出：0.17%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `retrieval.reranking` | 细分专业场景 | 0.11% | Mistral Nemo (22.7%) |
| `retrieval.embedding` | 细分专业场景 | 0.06% | text-embedding-3-large (27.1%) |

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

