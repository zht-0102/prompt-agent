# 动态探查与工具联动策略 (Probing Strategy v3.0)

本指南说明如何以低 Token 消耗完成精准代码与数据模型探查。**工程画像的目录映射与红线维护在 `references/fingerprints/*.md`**，本文件只关注检索策略本身。

---

## 〇、项目上下文与探查预算

### 0.1 MCP 解析先于工具调用

在任何代码或数据库工具调用前，先执行 `references/mcp-resolution.md`：

1. 确定目标项目目录；
2. 查找该目录向上的最近 `.mcp.json`；
3. 按项目记录服务名和能力，不读取敏感参数；
4. 为当前项目建立能力映射；
5. 多项目需求分别解析配置，不跨项目复用服务。

工具名不等于能力可用。只有被目标项目 `.mcp.json` 命中且能力匹配的服务，才可作为首选工具。

### 0.2 探查预算（全局约束）

- 单一探查阶段原则上 **≤ 8 次工具调用**；预算耗尽而证据仍不足时，停止探查，转为 `ask_question` 追问或在输出中标注"不确定 / 待确认"。
- 禁止全仓扫描（如无条件 `grep` 整库、递归列出全部目录）。每次检索必须携带从需求中拆解出的具体关键词。
- 阶段 0 的配置解析不计入代码探查预算；数据库、代码、影响面和浏览器验证分别计算预算。
- 已取得直接证据后停止继续扩大范围；重复查询同一文件、Symbol 或数据库元数据不增加有效证据。

---

## 一、关键词解耦

提取关键词组合，优先用"名词 + 动词"精确匹配类名 / 方法名：

- **业务名词**：如 `OrderSale`、`InboundNotice`、`WaveOrder`、`PurContract`
- **操作动词**：如 `Audit`、`BatchClose`、`Export`、`List`、`Save`

---

## 二、工具能力抽象与降级路径

不同 Agent 框架的工具名不同，按**能力**对号入座；首选工具缺位时必须走降级路径，而不是放弃探查：

| 能力 | 首选工具 | 降级方案 |
| :--- | :--- | :--- |
| 符号 / 调用图谱 | `codegraph explore` / `codegraph callers` | `grep_search` 方法名与调用点；`find_by_name` 类名 |
| 文件读取 | `view_file` | 任意等价读取工具 |
| 数据库查询 | 当前项目 `.mcp.json` 命中的 `postgres` / `oracle` / `mysql` 等 DB MCP | 转阶梯 2（本地 SQL 扫描） |
| 交互追问 | `ask_question` | 在输出中汇总 `[TODO: 待确认]` 问题清单 |

---

## 三、新增功能探查顺序（分支 A）

0. **先确认项目边界**：确保查询路径属于阶段 0 的目标项目或已登记的关联项目；否则停止并重新确认目标。
1. **优先图谱探索**：
   - 运行 `codegraph explore "<名词> Controller"` 或查询关键 Symbol。
   - 提取完整调用链：`Controller -> Interface/Service -> Dao/Mapper`。
2. **提取 3~5 行代码切片锚点**：
   - 观察路由注解与入参结构（如 `@RequestMapping(FUNC_PATH)`、`@Valid QueryDTO`）。
   - 观察通用保存 / 查询调用（如 `utilInterface.baseSaveFormData_` 或 `MapStruct INSTANCE.toVO`）。
3. **前端代码锚点定位**（按画像）：
   - **通用 SaaS**：按目标模块实际前端技术提取页面入口、请求调用和交互组件，不预设 `searchtoolbarCreate` 或 `$.ajax`。
   - **WMS / MDM / SSO 管理后台**：先识别目标页面实际使用的 `BiuTable`、`ProTable`、Ant Design Table 或自定义表格，再提取 columns、分页、请求封装和 `GatewayRoute`；不得预设某一个组件。
   - **Orion**：提取 JSP 表单 action 与原生 JS 交互函数。

---

## 四、BugFix 与影响面分析策略（分支 B）

1. **直接定位目标文件**：根据报错信息、URL、接口路径或方法名直接定位。
2. **向上追溯调用方（Callers）**：
   - 优先 `codegraph callers`；降级时 `grep_search` 方法名调用点。
   - 区分调用方类型：页面 / 定时任务 / 上游模块。
3. **识别共享依赖**：
   - 若修改涉及公共 Base 类（如 `BaseController`、`sws_framework_new`、`framework` 模块），在提示词中高亮警告：**"禁止修改公共基类签名，需做回归测试"**。

---

## 五、横切面与仓库边界探查

代码主链路定位完成后，只有在需求可能触及时才检查以下横切面；不要为每个简单展示字段需求全量探查：

| 横切面 | 触发条件 | 必须确认的证据 |
| :--- | :--- | :--- |
| 权限 | 新增入口、按钮、接口或菜单 | 路由权限、按钮权限、注解、角色校验和错误反馈 |
| 租户/组织 | WMS、MDM、SaaS 数据查询或写入 | 租户 ID、组织范围、数据权限过滤和上下文来源 |
| 事务/幂等 | 批量写入、状态变更、重试或异步流程 | 事务边界、唯一约束、重复提交处理和失败回滚 |
| 消息/任务 | MQ、事件、定时任务、异步方法或回调 | 生产者、消费者、消息体、重试和补偿路径 |
| 网关/API 契约 | 前后端联动、跨服务调用或路由变更 | GatewayRoute、API 模块、请求响应类型和兼容策略 |
| 文件/导入导出 | 上传、下载、Excel 或批量导入 | 文件大小/类型、权限、临时文件和异常清理 |

每个命中的横切面至少提取一个真实证据；未命中时明确记录“本轮未涉及”。

### 仓库边界

在最终 Prompt 中列出每个待修改文件所属的 Git 仓库、构建入口和生成目录。对于 Orion 这类顶层非单一仓库项目，必须区分后端模块仓库与 `shrj` / `gxgs` 前端仓库；对于 WMS 前后端分离项目，也必须分别标注 `wms-all` 与管理后台目录。

不得把构建产物、生成目录、IDE 文件或历史目录作为默认修改目标。

---

## 六、4 阶梯数据模型探测细则

### 阶梯 1：DB MCP 直连

- 确认已加载且属于当前项目的数据库 MCP（如 `postgres`、`oracle`、`mysql`）。
- 🚨 **只读红线**：仅允许 `SELECT` 与数据字典查询，严禁任何 INSERT / UPDATE / DELETE / DDL。
- **调用前 SQL 检查**：SQL 不得包含 `INSERT`、`UPDATE`、`DELETE`、`MERGE`、`CREATE`、`ALTER`、`DROP`、`TRUNCATE`、存储过程调用或其他写操作；无法证明只读时不调用。
- **结果脱敏**：只提取表、字段、类型、约束、注释和必要枚举值，不输出真实业务数据或连接参数。
- **脱敏**：连接串、口令一律以 `{{DB_URL}}`、`{{PASSWORD}}` 占位，不写入输出。
- **提取要素**：主键、状态枚举含义（0/1/2/3…）、逻辑删除（`is_deleted`）、租户 ID、字段注释。
- **漂移提示**：DB 实例 schema 可能与代码漂移；条件允许时与本地 DDL / Migration 交叉验证，不一致处注明。

参考字典查询（`{{表名}}` 替换为真实表名）：

**Postgres**：
```sql
SELECT c.column_name, c.data_type, c.is_nullable,
       col_description('{{schema}}.{{表名}}'::regclass, c.ordinal_position) AS comment
FROM information_schema.columns c
WHERE c.table_schema = '{{schema}}' AND c.table_name = '{{表名}}'
ORDER BY c.ordinal_position;
```

**Oracle**（`data_type` 在 `user_tab_columns`，注释在 `user_col_comments`，需关联）：
```sql
SELECT t.column_name, t.data_type, t.data_length, t.nullable, c.comments
FROM user_tab_columns t
LEFT JOIN user_col_comments c
       ON c.table_name = t.table_name AND c.column_name = t.column_name
WHERE t.table_name = '{{表名大写}}'
ORDER BY t.column_id;
```

### 阶梯 2：本地 SQL / DDL / Migration 脚本扫描
- 检索目录：`resources/sql/`、`db/migration/`、`*.sql`、项目 SQL 字典。
- 提取建表 DDL、字段类型及备注。

### 阶梯 3：ORM 实体 / 现存 Service SQL 反推
- 扫描 `*Entity.java`、`*PO.java`、`*DO.java`，或直接阅读对应 Service 中的 `SELECT / INSERT / UPDATE` 语句。

### 阶梯 4：人机交互 / Mock 兜底标注
- 交互模式：通过 `ask_question` 请用户提供表结构。
- 自动化模式：根据业务语义生成规范字段结构，标注 `[Mock]` 并打 `[TODO: 待人工确认真实字段]`。
