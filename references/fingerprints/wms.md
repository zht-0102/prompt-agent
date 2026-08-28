# 工程指纹：WMS 现代微服务

## 匹配特征
- 同时存在 `wms-all/` 与 `wms-admin/` 目录

## 默认假设与佐证方法
以下红线均为**默认假设**，注入最终 Prompt 前逐项佐证；无法佐证时在该条款后标注"（基于指纹推断，待确认）"。

| 默认假设 | 佐证方法 |
| :--- | :--- |
| Java 8 + Spring Boot 2.7 | 读取 `wms-all/**/pom.xml` 中的 `java.version` 与 spring-boot 版本 |
| MapStruct 为转换规范 | 检查 pom 是否含 mapstruct 依赖；抽查现存 `*Convert.java` |
| Umi Max + React 18 + TS | 读取 `wms-admin/package.json` 的 dependencies |
| Prettier 2空格 / 单引号 / 无分号 | 读取 `wms-admin/.prettierrc*` 实际配置 |
| 存在 `framework` 核心公共包 | 确认模块列表中存在该模块及其被依赖关系 |

## 红线（注入最终 Prompt）
- 🚨 **禁止手写 Bean 属性转换**：必须声明 MapStruct `*Convert` 接口（`@Mapper(componentModel = "spring")`），严禁逐字段 Getter/Setter 赋值。
- 🚨 **严禁修改 `framework` 核心公共包**：所有扩展代码置于业务子模块。
- 🚨 **前端规范**：遵循 `.prettierrc` 实际配置与 ProTable 标准用法；入参继承 `PageQuery`，返回统一 `PageResult<T>` 封装（以现存代码为准）。

## 探查目录映射
| 方向 | 位置 |
| :--- | :--- |
| 后端 | `wms-all/wms/wms-parent/.../controller`、`.../service`、`.../entity` |
| 前端 | `wms-admin/src/pages/<模块>/` |
| 数据层 | `wms-all/**/entity/`、MapStruct `*Convert.java` |
| 公共封装 | `PageQuery` / `PageResult` / `Result`（以现存类路径为准） |

## 交付备注
- DTO / VO / DO 分层与命名以现存模块为标杆，探查时一并提取。
