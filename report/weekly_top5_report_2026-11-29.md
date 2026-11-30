# weekly_top5_report_2026-11-29

- **统计周期**：`2026-11-23` 至 `2026-11-29`（连续完整 7 天）  
- **数据生成时间**：`2026-11-30 00:31:18`  

---

## 一、 核心榜单数据（榜单与首选应用）

### 1. Token 物理使用量前 5 模型

| 排名 | 模型名称 | 7天 Token 消耗 | 全平台消费份额占比 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | DeepSeek: DeepSeek V4.1 Flash 1017 | **90.663 T** | **5.46%** | 76.6:1 | $0.0360 / $0.5000 | $0.0200 / $0.1500 | Hermes Agent (45.6%) |
| 2 | Tencent: Hy4 flash | **30.812 T** | **0.17%** | 147.8:1 | $0.0350 / $0.1405 | $0.0350 / $0.1405 | Hermes Agent (81.3%) |
| 3 | DeepSeek: DeepSeek V4.1 Flash | **13.785 T** | **1.77%** | 41.9:1 | $0.0510 / $0.5670 | $0.0200 / $0.1800 | Hermes Agent (45.6%) |
| 4 | Z.ai: GLM 5.3 Flash | **12.216 T** | **2.09%** | 42.2:1 | $0.1050 / $0.3400 | $0.0459 / $0.0105 | Claude Code (47.6%) |
| 5 | OpenAI: GPT-6 Luna | **7.431 T** | **1.34%** | 21.5:1 | $0.1000 / $0.5000 | $0.0500 / $0.2500 | Hermes Agent (35.0%) |

### 2. 全平台消费份额前 5 模型

| 排名 | 模型名称 | 全平台消费份额占比 | 7天 Token 消耗 | I/O 比率 | 标称单价 (入/出, $/M) | 实际单价 (入/出, $/M) | 首选偏好应用 (Top 1 份额) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | Anthropic: Claude Opus 5.5 | **13.18%** | 6.454 T | 121.3:1 | $4.0000 / $20.0000 | $4.0000 / $20.0000 | Claude Code (78.7%) |
| 2 | Google: Gemini 4 Neon | **8.14%** | 2.591 T | 65.9:1 | $3.0000 / $15.0000 | $1.5000 / $7.5000 | pi (32.9%) |
| 3 | MoonshotAI: Kimi K3.1 Pro | **6.61%** | 4.695 T | 105.9:1 | $0.2530 / $8.8000 | $0.1900 / $8.9276 | Portkey AI (42.0%) |
| 4 | DeepSeek: DeepSeek V4.1 Flash 1017 | **5.46%** | 90.663 T | 76.6:1 | $0.0360 / $0.5000 | $0.0200 / $0.1500 | Hermes Agent (45.6%) |
| 5 | Anthropic: Claude Sonnet 5.5 | **4.74%** | 2.596 T | 60.3:1 | $2.0000 / $10.0000 | $2.0000 / $10.0000 | Claude Code (51.2%) |

### 3. 全平台消费份额前 5 厂商

| 排名 | 厂商名称 | 7天全平台消费份额占比 | 7天 Token 消耗总量 | 主力拉动模型 (单模型消费份额) |
|:---:|:---|:---:|:---:|:---|
| 1 | Anthropic | **28.61%** | 14.266 T | Claude Opus 5.5 (13.18%) |
| 2 | Google | **23.07%** | 10.782 T | Gemini 4 Neon (8.14%) |
| 3 | OpenAI | **14.81%** | 16.178 T | GPT-6.1 Sol (2.73%) |
| 4 | DeepSeek (深度求索) | **9.79%** | 110.936 T | DeepSeek V4.1 Flash 1017 (5.46%) |
| 5 | 月之暗面 (Moonshot AI) | **8.32%** | 5.629 T | Kimi K3.1 Pro (6.61%) |

---

## 二、 各模型详细指标数据

### 1. Token 使用量前 5 模型指标

#### 1.1 DeepSeek: DeepSeek V4.1 Flash 1017 (`deepseek/deepseek-v4.1-flash-20261017`)

- **总消耗 Token**：`90,662,535,622,807` (90.663T Tokens)
- **全平台消费份额占比**：`5.46%`
- **Token 输入/输出**：输入 Prompt `89,494,740,734,576` | 输出 Completion `1,167,794,888,231` | **I/O 比例：`76.64:1`**
- **官方标称单价**：标称输入 `$0.0360/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0100/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.6%`，累计 `8.16T` tokens） | 2. **Claude Code**（流量份额 `18.5%`，累计 `3.30T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.2 Tencent: Hy4 flash (`tencent/hy4-flash-20261116`)

- **总消耗 Token**：`30,811,599,012,643` (30.812T Tokens)
- **全平台消费份额占比**：`0.17%`
- **Token 输入/输出**：输入 Prompt `30,604,550,100,138` | 输出 Completion `207,048,912,505` | **I/O 比例：`147.81:1`**
- **官方标称单价**：标称输入 `$0.0350/M` | 标称输出 `$0.1405/M` | 缓存读取 `$0.0015/M`
- **供应商实际最低单价**：实际输入 `$0.0350/M` (Tencent) | 实际输出 `$0.1405/M` (Tencent) | 活跃供应商端点数：`1` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `81.3%`，累计 `2.91T` tokens） | 2. **Nous Research API**（流量份额 `11.3%`，累计 `404.3B` tokens）

#### 1.3 DeepSeek: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-20260910`)

- **总消耗 Token**：`13,785,295,612,739` (13.785T Tokens)
- **全平台消费份额占比**：`1.77%`
- **Token 输入/输出**：输入 Prompt `13,463,976,066,937` | 输出 Completion `321,319,545,802` | **I/O 比例：`41.90:1`**
- **官方标称单价**：标称输入 `$0.0510/M` | 标称输出 `$0.5670/M` | 缓存读取 `$0.0180/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1800/M` (Decart) | 活跃供应商端点数：`41` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.6%`，累计 `8.16T` tokens） | 2. **Claude Code**（流量份额 `18.5%`，累计 `3.30T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 1.4 Z.ai: GLM 5.3 Flash (`z-ai/glm-5.3-flash-20260826`)

- **总消耗 Token**：`12,216,287,009,626` (12.216T Tokens)
- **全平台消费份额占比**：`2.09%`
- **Token 输入/输出**：输入 Prompt `11,933,582,237,689` | 输出 Completion `282,704,771,937` | **I/O 比例：`42.21:1`**
- **官方标称单价**：标称输入 `$0.1050/M` | 标称输出 `$0.3400/M` | 缓存读取 `$0.0200/M`
- **供应商实际最低单价**：实际输入 `$0.0459/M` (Relace) | 实际输出 `$0.0105/M` (OpenInference) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `47.6%`，累计 `7.41T` tokens） | 2. **Hermes Agent**（流量份额 `18.7%`，累计 `2.91T` tokens）
- **优势细分场景**：`data.evaluation`

#### 1.5 OpenAI: GPT-6 Luna (`openai/gpt-6-luna-20260922`)

- **总消耗 Token**：`7,430,599,882,384` (7.431T Tokens)
- **全平台消费份额占比**：`1.34%`
- **Token 输入/输出**：输入 Prompt `7,100,604,243,027` | 输出 Completion `329,995,639,357` | **I/O 比例：`21.52:1`**
- **官方标称单价**：标称输入 `$0.1000/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0100/M`
- **供应商实际最低单价**：实际输入 `$0.0500/M` (OpenAI) | 实际输出 `$0.2500/M` (OpenAI) | 活跃供应商端点数：`7` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `35.0%`，累计 `1.55T` tokens） | 2. **Codex**（流量份额 `34.7%`，累计 `1.53T` tokens）
- **优势细分场景**：`writing.summarization`

### 2. 全平台消费份额前 5 模型指标

#### 2.1 Anthropic: Claude Opus 5.5 (`anthropic/claude-opus-5.5-20260921`)

- **全平台消费份额占比**：**`13.18%`**
- **总消耗 Token**：`6,453,607,438,458` (6.454T Tokens) | 调用请求数：`58,928,567`
- **Token 输入/输出**：输入 Prompt `6,400,857,254,342` | 输出 Completion `52,750,184,116` | **I/O 比例：`121.34:1`**
- **官方标称单价**：标称输入 `$4.0000/M` | 标称输出 `$20.0000/M` | 缓存读取 `$0.2000/M`
- **供应商实际最低单价**：实际输入 `$4.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$20.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`11` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `78.7%`，累计 `10.75T` tokens） | 2. **pi**（流量份额 `9.7%`，累计 `1.32T` tokens）
- **优势细分场景**：`assistance.workflow_control`

#### 2.2 Google: Gemini 4 Neon (`google/gemini-4-neon-20261118`)

- **全平台消费份额占比**：**`8.14%`**
- **总消耗 Token**：`2,591,090,141,665` (2.591T Tokens) | 调用请求数：`18,046,633`
- **Token 输入/输出**：输入 Prompt `2,552,355,243,360` | 输出 Completion `38,734,898,305` | **I/O 比例：`65.89:1`**
- **官方标称单价**：标称输入 `$3.0000/M` | 标称输出 `$15.0000/M` | 缓存读取 `$0.1500/M`
- **供应商实际最低单价**：实际输入 `$1.5000/M` (Google AI Studio) | 实际输出 `$7.5000/M` (Google AI Studio) | 活跃供应商端点数：`5` 家
- **偏好应用 (Top 2)**：1. **pi**（流量份额 `32.9%`，累计 `212.7B` tokens） | 2. **RunAI Coder**（流量份额 `21.7%`，累计 `140.3B` tokens）
- **优势细分场景**：`data.visualization`

#### 2.3 MoonshotAI: Kimi K3.1 Pro (`moonshotai/kimi-k3.1-pro-20261023`)

- **全平台消费份额占比**：**`6.61%`**
- **总消耗 Token**：`4,694,614,631,741` (4.695T Tokens) | 调用请求数：`62,874,980`
- **Token 输入/输出**：输入 Prompt `4,650,703,363,088` | 输出 Completion `43,911,268,653` | **I/O 比例：`105.91:1`**
- **官方标称单价**：标称输入 `$0.2530/M` | 标称输出 `$8.8000/M` | 缓存读取 `$0.1800/M`
- **供应商实际最低单价**：实际输入 `$0.1900/M` (Relace) | 实际输出 `$8.9276/M` (Relace) | 活跃供应商端点数：`23` 家
- **偏好应用 (Top 2)**：1. **Portkey AI**（流量份额 `42.0%`，累计 `877.1B` tokens） | 2. **pi**（流量份额 `20.1%`，累计 `420.6B` tokens）
- **优势细分场景**：`software.infrastructure_devops`

#### 2.4 DeepSeek: DeepSeek V4.1 Flash 1017 (`deepseek/deepseek-v4.1-flash-20261017`)

- **全平台消费份额占比**：**`5.46%`**
- **总消耗 Token**：`90,662,535,622,807` (90.663T Tokens) | 调用请求数：`1,143,273,191`
- **Token 输入/输出**：输入 Prompt `89,494,740,734,576` | 输出 Completion `1,167,794,888,231` | **I/O 比例：`76.64:1`**
- **官方标称单价**：标称输入 `$0.0360/M` | 标称输出 `$0.5000/M` | 缓存读取 `$0.0100/M`
- **供应商实际最低单价**：实际输入 `$0.0200/M` (OpenInference) | 实际输出 `$0.1500/M` (Sail Research) | 活跃供应商端点数：`34` 家
- **偏好应用 (Top 2)**：1. **Hermes Agent**（流量份额 `45.6%`，累计 `8.16T` tokens） | 2. **Claude Code**（流量份额 `18.5%`，累计 `3.30T` tokens）
- **优势细分场景**：`software.security_assessment`

#### 2.5 Anthropic: Claude Sonnet 5.5 (`anthropic/claude-sonnet-5.5-20260928`)

- **全平台消费份额占比**：**`4.74%`**
- **总消耗 Token**：`2,596,277,990,991` (2.596T Tokens) | 调用请求数：`62,007,935`
- **Token 输入/输出**：输入 Prompt `2,553,898,942,815` | 输出 Completion `42,379,048,176` | **I/O 比例：`60.26:1`**
- **官方标称单价**：标称输入 `$2.0000/M` | 标称输出 `$10.0000/M` | 缓存读取 `$0.1000/M`
- **供应商实际最低单价**：实际输入 `$2.0000/M` (Amazon Bedrock, Anthropic 等) | 实际输出 `$10.0000/M` (Amazon Bedrock, Anthropic 等) | 活跃供应商端点数：`8` 家
- **偏好应用 (Top 2)**：1. **Claude Code**（流量份额 `51.2%`，累计 `2.07T` tokens） | 2. **Descript**（流量份额 `16.3%`，累计 `659.2B` tokens）
- **优势细分场景**：`data.visualization`

---

## 三、 全平台任务场景大类与小类分布全景

> [!NOTE]
> **数据统计时间窗口说明**：全平台任务场景大类与小类分布数据来源于 OpenRouter 官方细分任务开销接口（`task-spend`）。根据接口元数据定义，其统计窗口为**过去 30 天滚动消费支出（Rolling 30-Day Window，`windowDays: 30`）**，以全平台各场景所消耗的美元金额为权重统计。该统计平滑了短期偶然波动，真实反映各模型在垂直生产场景与工作流中的中长期落地渗透情况（与周度榜单的 7 天滚动用量形成互补）。

### 1. 宏观大类分布概览

| 宏观大类 | 标识 Key | 全平台支出占比 | 细分小类数量 | 核心特征 |
|:---|:---:|:---:|:---:|:---|
| **Software** | `software` | **39.06%** | 10 个 | 相关业务场景 |
| **Data 数据处理加工** | `data` | **23.25%** | 7 个 | 非结构化数据抽取、格式清洗与转换 |
| **Information** | `information` | **13.95%** | 6 个 | 相关业务场景 |
| **Writing** | `writing` | **7.07%** | 4 个 | 相关业务场景 |
| **Assistance** | `assistance` | **6.24%** | 5 个 | 相关业务场景 |
| **Creative** | `creative` | **5.84%** | 2 个 | 相关业务场景 |
| **Media** | `media` | **4.37%** | 4 个 | 相关业务场景 |
| **Retrieval** | `retrieval` | **0.23%** | 2 个 | 相关业务场景 |

### 2. 全量大类与小类明细表

#### 2.1 Software（全平台支出：39.06%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `software.implementation` | 细分专业场景 | 16.00% | Claude Opus 5.5 (20.4%) |
| `software.debugging` | 细分专业场景 | 7.15% | Claude Opus 5.5 (17.2%) |
| `software.code_review` | 细分专业场景 | 4.63% | Claude Opus 5.5 (19.8%) |
| `software.testing_verification` | 细分专业场景 | 2.76% | Claude Opus 5.5 (18.6%) |
| `software.security_assessment` | 细分专业场景 | 2.65% | DeepSeek V4.1 Flash 1017 (22.7%) |
| `software.infrastructure_devops` | 细分专业场景 | 2.05% | Claude Opus 5.5 (20.0%) |
| `software.architecture_requirements_planning` | 细分专业场景 | 1.45% | Claude Opus 5.5 (24.0%) |
| `software.code_explanation_documentation` | 细分专业场景 | 1.35% | Claude Opus 5.5 (21.3%) |
| `software.refactoring_optimization` | 细分专业场景 | 0.91% | Claude Opus 5.5 (25.2%) |
| `software.database_sql` | 细分专业场景 | 0.11% | GPT-6 Astra Pro (13.5%) |

#### 2.2 Data 数据处理类（全平台支出：23.25%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `data.classification_tagging` | 细分专业场景 | 7.77% | jev-1.13-20260917 (6.2%) |
| `data.evaluation` | 细分专业场景 | 6.57% | Claude Opus 5.5 (11.9%) |
| `data.extraction` | 细分专业场景 | 5.04% | Gemini 4 Argon (7.1%) |
| `data.analysis` | 细分专业场景 | 1.90% | Claude Opus 5.5 (14.3%) |
| `data.transformation` | 细分专业场景 | 1.12% | GPT-6 Astra (9.7%) |
| `data.reconciliation_consolidation` | 细分专业场景 | 0.73% | Claude Opus 5.5 (12.3%) |
| `data.visualization` | 细分专业场景 | 0.11% | Gemini 4 Neon (19.7%) |

#### 2.3 Information（全平台支出：13.95%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `information.context_grounded_qa` | 细分专业场景 | 5.73% | Claude Opus 5.5 (12.1%) |
| `information.research_synthesis` | 细分专业场景 | 3.23% | Claude Opus 5.5 (15.7%) |
| `information.planning_decision_support` | 细分专业场景 | 1.72% | Claude Opus 5.5 (15.4%) |
| `information.factual_qa` | 细分专业场景 | 1.41% | Claude Opus 5.5 (13.3%) |
| `information.math_logic` | 细分专业场景 | 1.12% | Gemini 4 Carbon (11.5%) |
| `information.explanation_tutoring` | 细分专业场景 | 0.74% | Claude Opus 5.5 (12.1%) |

#### 2.4 Writing（全平台支出：7.07%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `writing.drafting` | 细分专业场景 | 4.55% | Claude Opus 5.5 (12.8%) |
| `writing.rewriting_editing` | 细分专业场景 | 1.36% | Claude Opus 5.5 (15.0%) |
| `writing.summarization` | 细分专业场景 | 0.68% | Claude Opus 5.5 (11.5%) |
| `writing.translation_localization` | 细分专业场景 | 0.47% | Claude Opus 5.5 (6.2%) |

#### 2.5 Assistance（全平台支出：6.24%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `assistance.service_issue_resolution` | 细分专业场景 | 2.02% | Claude Opus 5.5 (11.9%) |
| `assistance.transactional_assistance` | 细分专业场景 | 1.78% | Claude Opus 5.5 (20.8%) |
| `assistance.workflow_control` | 细分专业场景 | 1.58% | Claude Opus 5.5 (31.5%) |
| `assistance.casual_conversation` | 细分专业场景 | 0.53% | Claude Opus 5.5 (12.9%) |
| `assistance.advice_coaching` | 细分专业场景 | 0.33% | Claude Opus 5.5 (10.5%) |

#### 2.6 Creative（全平台支出：5.84%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `creative.interactive_roleplay` | 细分专业场景 | 4.85% | Gemini 4 Argon (10.2%) |
| `creative.creative_writing` | 细分专业场景 | 0.99% | Claude Opus 5.5 (9.9%) |

#### 2.7 Media（全平台支出：4.37%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `media.image_generation_editing` | 细分专业场景 | 2.67% | Nano Banana 2 (Gemini 3.1 Flash Image) (21.8%) |
| `media.video_generation` | 细分专业场景 | 1.22% | seedance-2.5-20260807 (18.4%) |
| `media.speech_transcription` | 细分专业场景 | 0.32% | mai-transcribe-2-20260903 (30.6%) |
| `media.speech_synthesis` | 细分专业场景 | 0.17% | eleven-v4-20260930 (22.6%) |

#### 2.8 Retrieval（全平台支出：0.23%）

| 细分小类标签 (`tag`) | 中文业务场景 | 全平台支出占比 | 场景领跑模型（市场份额） |
|:---|:---|:---:|:---|
| `retrieval.reranking` | 细分专业场景 | 0.13% | Mistral Nemo (16.3%) |
| `retrieval.embedding` | 细分专业场景 | 0.10% | text-embedding-3-large (14.3%) |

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

