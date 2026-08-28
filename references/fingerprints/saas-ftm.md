# 工程指纹：SaaS / FTM 4层单体

## 匹配特征
- 根目录平铺数十个 `sw.saas.*` / `sw.dev.*` 目录

## 默认假设与佐证方法
以下红线均为**默认假设**，注入最终 Prompt 前逐项佐证；无法佐证时在该条款后标注"（基于指纹推断，待确认）"。

| 默认假设 | 佐证方法 |
| :--- | :--- |
| Java 8 + Spring + JdbcTemplate + Postgres | 读取 pom 依赖；检索数据源配置（`*.properties` / `*.xml` 中是否含 postgresql） |
| 4 层架构成立 | 抽查一个模块，确认存在 `controller` / `interface` / `service` / `web` 子模块 |
| jQuery IIFE + swModel 前端 | 抽查 `sw.saas.<模块>.web/.../model/` 下 js，确认 `(function(){...})()` 与 `swModel["..."]` 写法 |
| 参数化查询规范 | 抽查现存 Service，确认 `utilInterface` / PreparedStatement 参数化用法 |

## 红线（注入最终 Prompt）
- 🚨 **4 层架构**：严格保持 `Controller -> Interface -> InterfaceImpl -> JdbcTemplate/UtilInterface`。Controller 仅做薄层参数转发，严禁引入新架构层。
- 🚨 **前端技术栈保持**：维持 `swModel["模块"]` + `$.ajax` + `searchtoolbarCreate`，严禁引入 Vue / React。
- 🚨 **最小 Diff**：严禁顺手重构无关代码或重命名已有变量。
- 🚨 **参数化查询**：SQL 必须参数化执行，严禁字符串拼接。

## 探查目录映射
| 方向 | 位置 |
| :--- | :--- |
| 控制层 | `sw.saas.<模块>.controller` |
| 业务层 | `sw.saas.<模块>.interface`、`sw.saas.<模块>.service` |
| 前端 | `sw.saas.<模块>.web/.../model/<模块>/` |
| 数据层 | `sw.saas.<模块>.entity`；Postgres MCP（schema 多为 `ftm_*` 等） |

## 交付备注
- 通用保存 / 查询调用（如 `utilInterface.baseSaveFormData_`）以现存代码实际方法名为准，探查时提取。
