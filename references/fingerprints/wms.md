# 工程指纹：WMS 后端现代微服务

## 匹配特征
- 目标目录存在 `wms/`、`framework/` 或 `gateway-unite/`
- 存在 Maven `pom.xml`，并在 `wms/` 或 `mdm/` 下形成多模块结构

## 默认假设与佐证方法
以下红线均为**默认假设**，注入最终 Prompt 前逐项佐证；无法佐证时在该条款后标注"（基于指纹推断，待确认）"。

| 默认假设 | 佐证方法 |
| :--- | :--- |
| Java 8 + Spring Boot 2.7 | 读取目标模块 `pom.xml` 中的 `java.version` 与 Spring Boot 版本 |
| MapStruct 为转换规范 | 检查目标模块 pom 是否含 MapStruct 依赖；抽查现存 `*Convert.java` |
| 存在 `framework` 核心公共包 | 确认目标项目存在该模块及其被依赖关系 |
| MyBatis 或项目统一数据访问封装 | 读取目标模块依赖，并抽查 Mapper、Service 和 SQL 映射文件 |

## 红线（注入最终 Prompt）
- 🚨 **禁止手写 Bean 属性转换**：必须遵循现存 MapStruct `*Convert` 接口或项目已有转换封装，严禁逐字段复制后假设其为统一规范。
- 🚨 **严禁修改 `framework` 核心公共包**：所有扩展代码置于业务子模块；确需修改时必须单独说明影响面。
- 🚨 **后端规范**：DTO / VO / DO、Mapper、Service、Controller、分页和统一返回封装必须以目标模块现存实现为准，不得套用其他 WMS 模块的类型名称。

## 探查目录映射
| 方向 | 位置 |
| :--- | :--- |
| 后端 | `wms/**/src/main/java/**/controller`、`service`、`entity`、`mapper` |
| 数据层 | `wms/**/src/main/resources`、实体、Mapper 与 SQL 映射文件 |
| 公共封装 | `PageQuery` / `PageResult` / `Result`（以现存类路径为准） |
| 公共模块 | `framework/`（默认只读） |

## 交付备注
- 先确认需求所属服务和 API 模块，再提取 DTO、VO、DO、Mapper、Service、Controller 的真实路径。
- 后端与管理后台同时参与时，另加载对应的管理后台指纹，不将前端规则注入后端 Prompt。
