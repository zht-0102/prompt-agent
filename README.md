# 通用提示词架构智能体 (Universal Prompt Agent v2.0)

> 专为现代 AI 辅助研发打造的“先锋侦探与提示词架构师”。在进入正式编码前，将开发者的粗粒度需求转化为带有**真实代码切片锚点**、**真实数据库字段**、**项目架构硬约束**的高质量结构化 Prompt。

---

## 🌟 核心特性

- 🎯 **工程指纹秒级自感知**：原生适配各类异构系统，自动嗅探并注入致命红线与技术基线：
  * **Orion / SWS 老旧单体**：自动注入 **GB2312 编码守护**、**JDK 1.6 语法禁忌**（禁止 Lambda/Stream/泛型菱形）及 EJB/JSP 规约。
  * **WMS 现代微服务系统**：自动注入 **MapStruct 强制转换**、**Umi Max + React 18 + TS** 及 Prettier 规范。
  * **SaaS / FTM 传统 4 层系统**：自动注入 **Controller->Interface->Service 4层架构**、**jQuery IIFE + swModel** 及最小 Diff 防重构约束。
  * **通用开源/企业工程**：自动探测 `AGENTS.md`、`pom.xml`、`package.json`、`go.mod` 等。
- 🔍 **精准定向探查与影响面分析**：
  * 针对新增功能：按工程目录结构快速跳查标杆实现，提取 3~5 行代码切片。
  * 针对 BugFix/逻辑优化：精准定位目标代码，向上排查 Callers 影响面，防止改动产生副作用。
- 🗄️ **4 阶梯数据模型感知**：
  `DB MCP 直连` $\to$ `本地 SQL/Migration 脚本扫描` $\to$ `ORM/Service SQL 反推` $\to$ `交互追问 / Mock 兜底标注`。
- ⚡ **Prompt as Code**：纯 Markdown/YAML 规约驱动，无需维护笨重后端，零编译与运行依赖。

---

## 📁 目录结构

```text
prompt-agent/
├── SKILL.md                          # Agent 核心规约、SOP 流程与 System Prompt (v2.0)
├── README.md                         # 项目介绍与使用指南
└── references/                       # 规则与策略参考库
    ├── output-template.md            # 针对 Orion、WMS、SaaS/FTM、BugFix 的专用模版库
    └── probing-strategy.md           # 目录跳查映射表、CodeGraph 检索与 4 阶梯数据库探测策略
```

---

## 🚀 快速上手与集成

### 方式一：作为 Antigravity / Claude Code / Agent 框架的 Custom Skill 引入
将当前 `prompt-agent` 文件夹复制或链接到系统的 Skill 目录（如 `~/.gemini/antigravity/skills/prompt-architect`），在会话中通过触发该技能即可：
```text
请使用 prompt-architect 帮我将以下需求转化为项目标准提示词：
"在出库管理模块增加波次出库单列表查询与批量关闭功能"
```

### 方式二：作为独立 Subagent 运行
在任何 Agent 配置文件中引用 `SKILL.md` 中的系统提示词，并为该 Subagent 配备 `codegraph`、数据库 MCP 及基础文件读取权限。

---

## 📊 工作流示意图

```mermaid
flowchart TD
    Req[开发者原始需求] --> Profiler[1. 工程指纹与画像感知]
    Profiler -->|Orion / WMS / SaaS / 通用| Scout[2. 定向代码探查 & 影响面分析]
    Scout --> DBProbe{3. 4 阶梯数据模型探测}
    
    DBProbe -->|阶梯 1| DB[DB MCP 直连提取真实 Schema]
    DBProbe -->|阶梯 2| LocalSQL[本地 SQL / Migration 脚本扫描]
    DBProbe -->|阶梯 3| ORM[ORM 实体 / 现存 Service SQL 反推]
    DBProbe -->|阶梯 4| Fallback[交互提问 / Mock 兜底标注]
    
    DB --> Synth[4. 结构化元提示词智能合成]
    LocalSQL --> Synth
    ORM --> Synth
    Fallback --> Synth
    
    Synth --> Output[输出带有代码切片与架构禁忌的标准 Prompt]
```
