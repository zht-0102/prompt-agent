# 动态探查与工具联动策略 (Probing Strategy v2.1)

本指南说明如何以低 Token 消耗完成精准代码与数据模型探查。**工程画像的目录映射与红线维护在 `references/fingerprints/*.md`**，本文件只关注检索策略本身。

---

## 〇、探查预算（全局约束）

- 单一探查阶段原则上 **≤ 8 次工具调用**；预算耗尽而证据仍不足时，停止探查，转为 `ask_question` 追问或在输出中标注"不确定 / 待确认"。
- 禁止全仓扫描（如无条件 `grep` 整库、递归列出全部目录）。每次检索必须携带从需求中拆解出的具体关键词。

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
| 数据库查询 | `postgres` / `oracle` 等 DB MCP | 转阶梯 2（本地 SQL 扫描） |
| 交互追问 | `ask_question` | 在输出中汇总 `[TODO: 待确认]` 问题清单 |

---

## 三、新增功能探查顺序（分支 A）

1. **优先图谱探索**：
   - 运行 `codegraph explore "<名词> Controller"` 或查询关键 Symbol。
   - 提取完整调用链：`Controller -> Interface/Service -> Dao/Mapper`。
2. **提取 3~5 行代码切片锚点**：
   - 观察路由注解与入参结构（如 `@RequestMapping(FUNC_PATH)`、`@Valid QueryDTO`）。
   - 观察通用保存 / 查询调用（如 `utilInterface.baseSaveFormData_` 或 `MapStruct INSTANCE.toVO`）。
3. **前端代码锚点定位**（按画像）：
   - **SaaS/FTM**：提取 `searchtoolbarCreate` 按钮定义及 `$.ajax` 调用。
   - **WMS**：提取 `ProTable` 的 `columns` 配置与 request 分页绑定。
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

## 五、4 阶梯数据模型探测细则

### 阶梯 1：DB MCP 直连

- 🚨 **只读红线**：仅允许 `SELECT` 与数据字典查询，严禁任何 INSERT / UPDATE / DELETE / DDL。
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
