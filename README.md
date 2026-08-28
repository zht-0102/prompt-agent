# 通用提示词架构智能体 (Universal Prompt Agent v3.0)

> 专为现代 AI 辅助研发打造的"先锋侦探与提示词架构师"。在进入正式编码前，将开发者的粗粒度需求转化为带有**真实代码切片锚点**、**真实数据库字段**、**项目架构硬约束**的高质量结构化 Prompt。

---

## 🌟 核心特性

- 🎯 **工程指纹秒级自感知**：原生适配各类异构系统，自动嗅探并注入技术基线与红线（v3.0 起红线均为"默认假设"，注入前强制佐证）：
  * **Orion / SWS 老旧单体**：GB2312 编码守护、JDK 1.6 语法禁忌（禁止 Lambda/Stream/泛型菱形）及 EJB/JSP 规约。
  * **WMS 现代微服务系统**：MapStruct 强制转换、Umi Max + React 18 + TS 及 Prettier 规范。
  * **WMS / MDM / SSO 管理后台**：分别加载项目级前端指纹，不混用依赖版本、请求封装和认证规则。
  * **通用 SaaS 工程**：根据目标模块实际代码识别分层、前端技术、数据访问方式和最小 Diff 约束，不绑定 FTM 或单一业务域。
  * **通用开源/企业工程**：自动探测 `AGENTS.md`、`pom.xml`、`package.json`、`go.mod` 等。
- 🧭 **需求澄清前置**：探查前先一次性确认范围、边界、交互歧义；所有代决策写入输出"假设与默认值"章节，避免下游猜错意图。
- 🔍 **精准定向探查与影响面分析**：
  * 针对新增功能：按工程目录结构快速跳查标杆实现，提取 3~5 行代码切片。
  * 针对 BugFix/逻辑优化：精准定位目标代码，向上排查 Callers 影响面，防止改动产生副作用。
- 🧭 **项目级 MCP 优先**：先解析目标项目最近的 `.mcp.json`，再按能力选择 CodeGraph、文件、数据库、浏览器和日志服务，禁止跨项目复用配置。
- 🗄️ **4 阶梯数据模型感知**（v3.0 起 DB MCP 直连强制只读红线）：
  `DB MCP 直连(只读)` → `本地 SQL/Migration 脚本扫描` → `ORM/Service SQL 反推` → `交互追问 / Mock 兜底标注`。
- ✅ **交付前自检门禁**：逐项校验无捏造、无样例残留、无占位符残留后方可输出。
- ⚡ **Prompt as Code**：纯 Markdown/YAML 规约驱动，无需维护笨重后端，零编译与运行依赖。

---

## 📁 目录结构

```text
prompt-agent/
├── SKILL.md                          # Agent 核心规约、SOP 流程与 System Prompt (v3.0)
├── README.md                         # 项目介绍与使用指南
├── references/                       # 规则与策略参考库
│   ├── mcp-resolution.md             # 项目级 MCP 解析、归属和安全门禁
│   ├── evidence-and-trust.md         # 规则优先级、内容可信度与证据追踪
│   ├── output-template.md            # 针对 Orion、WMS、通用 SaaS、BugFix 的专用模版库
│   ├── probing-strategy.md           # CodeGraph 检索、工具降级与 4 阶梯数据库探测策略
│   └── fingerprints/                 # 工程指纹库（每画像一文件，主规约按需加载）
│       ├── orion.md                  #   Orion / SWS 老旧单体
│       ├── wms.md                    #   WMS 后端现代微服务
│       ├── wms-admin.md              #   WMS 管理后台
│       ├── mdm-admin.md              #   MDM 管理后台
│       ├── sso-admin.md              #   SSO 管理后台
│       └── saas.md                   #   通用 SaaS 工程
└── examples/                         # 端到端演示样例（虚构数据，严禁直接抄入输出）
    ├── example-new-feature.md        #   新增功能类完整示例（通用 SaaS）
    ├── example-bugfix.md             #   缺陷修复类完整示例（WMS）
    └── project-context-regression.md #   六个工程的上下文回归清单
```

---

## 🚀 快速上手与集成

### 方式一：作为 Antigravity / Claude Code / Agent 框架的 Custom Skill 引入
将当前 `prompt-agent` 文件夹复制或链接到系统的 Skill 目录（如 `~/.gemini/antigravity/skills/prompt-architect`），在会话中通过触发该技能即可：
```text
请使用 prompt-architect 帮我将以下需求转化为项目标准提示词：
"在出库管理模块增加波次出库单列表查询与批量关闭功能"
```

> 💡 frontmatter 中的 `tools` 字段为能力声明，具体工具名需按目标框架适配（Claude Code 用 `allowed-tools`，Gemini/Antigravity 用 `tools`）。

### 方式二：作为独立 Subagent 运行
在任何 Agent 配置文件中引用 `SKILL.md` 中的系统提示词，并为该 Subagent 配备调用图谱、数据库 MCP 及基础文件读取权限。

---

## 📊 工作流示意图

```mermaid
flowchart TD
    Req[开发者原始需求] --> Context[0. 项目上下文与 MCP 解析<br/>定位目录 + 读取 .mcp.json]
    Context --> Profiler[1. 工程指纹识别<br/>加载指纹文件 + 佐证假设]
    Profiler -->|Orion / WMS / SaaS / 通用| Clarify[1.5 需求澄清<br/>ask_question 一次性对齐]
    Clarify --> Scout[2. 定向代码探查 & 影响面分析]
    Scout --> DBProbe{3. 4 阶梯数据模型探测}

    DBProbe -->|阶梯 1 只读| DB[DB MCP 直连提取真实 Schema]
    DBProbe -->|阶梯 2| LocalSQL[本地 SQL / Migration 脚本扫描]
    DBProbe -->|阶梯 3| ORM[ORM 实体 / 现存 Service SQL 反推]
    DBProbe -->|阶梯 4| Fallback[交互提问 / Mock 兜底标注]

    DB --> Synth[4. 结构化合成 + 交付前自检]
    LocalSQL --> Synth
    ORM --> Synth
    Fallback --> Synth

    Synth --> Output[输出带代码切片、架构红线与 DoD 的标准 Prompt]
```

---

## 📝 v3.0 变更摘要

| 类别 | 变更 |
| :--- | :--- |
| 正确性 | 模板库所有示例切片加显式【样例开始/结束】标记，杜绝被当成真实证据输出 |
| 正确性 | 修复 Oracle 字典查询 SQL（原 `user_col_comments` 缺 `data_type`，改为关联 `user_tab_columns`） |
| 安全 | DB MCP 直连强制只读红线；新增敏感信息脱敏原则 |
| 流程 | 新增阶段 1.5 需求澄清；新增交付前自检门禁 |
| 流程 | 阶段 2 / 阶段 4 明确 references 文件的加载时机（渐进式披露） |
| 流程 | 指纹表从"硬约束"改为"默认假设 + 佐证方法"，无法佐证时标注待确认 |
| 结构 | 工程指纹拆出 `references/fingerprints/*.md`，新增画像只需增一文件 |
| 可移植 | 工具按能力抽象描述，提供 codegraph → grep_search 降级路径 |
| 示例 | 新增 `examples/` 端到端演示（新增功能 + BugFix 各一） |
| 格式 | 统一 `{{...}}` 占位符语法；修复 `$\to$` LaTeX 渲染问题；外层模板改用四反引号围栏避免嵌套失效 |
| MCP | 新增项目级 `.mcp.json` 解析、服务归属、能力映射和敏感配置脱敏协议 |
| 指纹 | 拆分 WMS 后端、WMS Admin、MDM Admin、SSO Admin，并将 SaaS 指纹通用化为 `saas.md` |
| 输出 | 最终 Prompt 强制包含项目上下文、MCP 使用记录和降级路径 |
