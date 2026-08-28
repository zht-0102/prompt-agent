# 动态探查与工具联动策略 (Probing Strategy v2.0)

本指南说明了 Prompt Agent 在面对不同架构工程（Orion、WMS、SaaS/FTM、通用）时，如何高效、低 Token 消耗地完成精准代码与数据模型探查。

---

## 一、 工程指纹嗅探与目录跳查映射表

在探查前，先通过根目录特征确定工程类型，直接使用预设的目录跳查规则：

| 工程类型 | 特征目录/文件 | 后端核心探查目录 | 前端核心探查目录 | 数据持久层探查位置 |
| :--- | :--- | :--- | :--- | :--- |
| **Orion / SWS** | `shrj/`, `gxgs/`, `lib/` (无 Maven) | `lib/sws_ierp_<模块>_new/src/` | `shrj/ierp/cn/subsys/<模块>/` | `sws_ierp_model/`, `lib/**/META-INF/` |
| **WMS** | `wms-all/`, `wms-admin/` | `wms-all/wms/wms-parent/.../` | `wms-admin/src/pages/<模块>/` | `wms-all/**/entity/`, MapStruct `*Convert` |
| **SaaS / FTM** | 平铺 `sw.saas.*`, `sw.dev.*` | `sw.saas.<模块>.controller`<br>`sw.saas.<模块>.interface`<br>`sw.saas.<模块>.service` | `sw.saas.<模块>.web/.../model/<模块>/` | `sw.saas.<模块>.entity`<br>`Postgres MCP` (Schema: `ftm_*`) |
| **通用工程** | `pom.xml`, `go.mod`, `package.json` | 依标准包结构 (`src/main/java`, `controllers/`, etc.) | `src/`, `components/`, `pages/` | `models/`, `entity/`, `schema.prisma` |

---

## 二、 CodeGraph 与文本检索联动策略

### 1. 动词与业务名词解耦
提取关键词组合：
- **业务名词**：如 `OrderSale`、`InboundNotice`、`WaveOrder`、`PurContract`
- **操作动词**：如 `Audit`、`BatchClose`、`Export`、`List`、`Save`

### 2. 新增功能探查顺序
1. **优先 CodeGraph 探索**：
   - 运行 `codegraph explore "<名词> Controller"` 或查询关键 Symbol。
   - 提取完整调用链：`Controller -> Interface/Service -> Dao/Mapper`。
2. **提取 3~5 行代码切片锚点**：
   - 观察路由注解与入参结构（如 `@RequestMapping(FUNC_PATH)`、`@Valid QueryDTO`）。
   - 观察通用保存/查询调用（如 `utilInterface.baseSaveFormData_` 或 `MapStruct.INSTANCE.toVO`）。
3. **前端代码锚点定位**：
   - **SaaS/FTM**：提取 `searchtoolbarCreate` 按钮定义及 `$.ajax` 调用方法。
   - **WMS**：提取 `ProTable` 的 `columns` 配置与 request 分页绑定。
   - **Orion**：提取 JSP 表单 action 与原生 JS 交互函数。

### 3. BugFix 与影响面分析策略（Impact Analysis）
当需求为修复缺陷或优化现有逻辑时：
1. **直接定位目标文件**：根据报错信息、URL 或方法名直接定位。
2. **向上追溯调用方（Callers）**：
   - 使用 CodeGraph `callers` 查看调用源头（哪些页面、定时任务或上游模块调用了该方法）。
3. **识别共享依赖**：
   - 若修改涉及公共 Base 类（如 `BaseController`、`sws_framework_new`、`framework` 模块），在提示词中高亮警告：**“禁止修改公共基类签名，需做回归测试”**。

---

## 三、 4 阶梯数据模型探测策略

### 阶梯 1：DB MCP 直连
- **Postgres (SaaS/FTM)**：调用 Postgres MCP 查询对应表字段及注释。
- **Oracle / MySQL**：调用对应 MCP 执行 `SELECT column_name, data_type, comments FROM user_col_comments WHERE table_name = '...'`。
- 提取关键要素：主键、状态枚举（0/1/2/3 等含义）、逻辑删除（`is_deleted`）、租户 ID。

### 阶梯 2：本地 SQL / DDL / Migration 脚本扫描
- 检索本地目录：`resources/sql/`、`db/migration/`、`*.sql`。
- 提取建表 DDL、字段类型及备注信息。

### 阶梯 3：ORM 实体 / 现存 Service SQL 反推
- 扫描 `*Entity.java`、`*PO.java` 或直接阅读对应 Service 中的 `SELECT / INSERT / UPDATE` SQL 语句。

### 阶梯 4：人机交互 / Mock 兜底标注
- 交互模式：通过 `ask_question` 请用户提供表结构。
- 自动化模式：根据业务语义生成规范字段结构，并在提示词中打上 `[TODO: 待人工确认真实字段]`。
