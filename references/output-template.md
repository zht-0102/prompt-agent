# 提示词输出标准模版库 (Output Template Suite v3.0)

本文件定义 Prompt Architect 针对 SaaS/FTM、WMS、Orion、BugFix 与通用场景的标准交付产物。

---

## 全局模版规约（合成前必须遵守）

1. **占位符语法**：所有 `{{...}}` 均为待填充槽位，必须用探查结果或用户确认内容替换；交付时不允许残留任何未填充的 `{{...}}`。
2. **样例标记**：被 `【样例开始】` / `【样例结束】` 包裹的内容是**演示用虚构数据**，仅用于展示格式与信息密度。**严禁直接输出**，必须整体替换为本轮真实探查结果。
3. **来源标注**：关键锚点（路径 / 表名 / 字段）后标注 `[已探查]`（本轮工具证据）/ `[推断]`（指纹或上下文推断，须附"待确认"）/ `[Mock]`（兜底生成，必须同时携带 `[TODO: 待人工确认真实字段]`）。
4. **体量控制**：单条切片 ≤ 5 行，切片总数 ≤ 8。
5. **项目上下文必填**：每份最终 Prompt 必须包含以下区块，且只能填写本轮实际探查结果：

```markdown
## 项目上下文
- 目标项目：`[真实项目目录]`
- 关联项目：`[无则填写“无”]`
- 项目规则来源：`[AGENTS.md / CLAUDE.md / 其他实际路径]`

## MCP 使用记录
- 配置来源：`[实际命中的 .mcp.json 路径]`
- 已使用能力：`[实际使用的能力]`
- 未使用能力及原因：`[实际原因]`
- 降级路径：`[无则填写“未降级”]`
```

6. **敏感信息禁止出现**：上下文和 MCP 记录不得包含密码、Token、API Key、连接串、JDBC URL 或真实业务数据。
7. **项目边界**：关联项目的代码只能作为明确标注的证据来源，不能把关联项目的技术栈、格式规则或数据库结论自动套用到目标项目。

---

## 模版一：SaaS / FTM 4层架构专用模版

````markdown
# 任务目标
在 FTM {{具体模块}} 实现 {{具体业务动作}}。
非目标（Non-Goals）：{{明确不改动的范围}}。

# 项目技术基线与架构红线（严禁触犯）
（以下红线来自指纹库，佐证结论：{{逐项佐证结果；无法佐证的条款标注"基于指纹推断，待确认"}}）
- 技术栈：Java 8 + Spring + JdbcTemplate + Postgres + jQuery 原生 (IIFE)
- 架构硬约束：严格保持 4 层单体架构（`Controller -> Interface -> InterfaceImpl -> JdbcTemplate/UtilInterface`）。Controller 仅做薄层参数转发，严禁引入新架构层。
- 前端硬约束：严格遵守 `swModel["模块"]` 与 `(function(){ ... })()` IIFE 规范，使用 `$.ajax` 与 `searchtoolbarCreate`，**严禁引入 Vue/React**。
- 修改原则：**严格遵守最小 Diff 原则**，严禁顺手重构无关代码或重命名已有变量。
- SQL 规范：必须使用参数化查询，严禁 SQL 拼接。

# 现有代码参考与关键切片（基于精准代码探查）
【样例开始 —— 以下为演示用虚构数据，严禁直接输出，替换为本轮探查结果】
- 【控制层参考】[已探查]：`sw.saas.ftm.controller.OrderSaleController.java`
  ```java
  @RequestMapping(FUNC_PATH)
  public ResultObject audit(@RequestParam Map<String, Object> params) {
      return ResultObject.wrapData(orderSaleInterface.audit(params));
  }
  ```
- 【业务层参考】[已探查]：`sw.saas.ftm.service.impl.OrderSaleInterfaceImpl.java`
  ```java
  @Transactional
  public int batchAudit(List<String> ids, int targetStatus) {
      // 状态校验与 utilInterface 参数化执行
  }
  ```
- 【前端参考】[已探查]：`sw.saas.ftm.web/.../static/public/saas/ftm/model/ordersale/ordersale.js`
  ```javascript
  swModel["ordersale"] = (function() {
      // searchtoolbarCreate 注册按钮及 $.ajax 调用
  })();
  ```
【样例结束】

# 数据模型与字段规范（数据来源：{{阶梯1 DB MCP / 阶梯2 本地SQL / 阶梯3 ORM反推 / 阶梯4 Mock}}）
- 涉及表：`{{表名}}`
- 关键字段：
  * {{字段名}}（{{类型}}，{{主键/约束/含义}}）
  * {{状态字段}}（{{类型}}：{{枚举值及含义，如 0-草稿, 1-审批中, 2-已通过}}）
- 未确认字段一律标注 `[TODO: 待人工确认真实字段]`。

# 实施路径与断言式验收准则（DoD）
1. **后端实现**：{{新增方法/层次的实施要点}}，增加 `@Transactional` 事务保护与状态前置校验。
2. **前端实现**：{{按钮/表单注册点}}，获取选中项并异步提交。
3. **验收断言 (DoD)**：
   - [ ] {{正常路径断言，如：勾选符合条件单据，调用成功并更新状态，列表刷新}}
   - [ ] {{异常边界断言，如：包含不符合条件的数据时，中断并弹出中文友好错误提示，不产生脏数据}}

# 假设与默认值
- {{假设 1 及依据；无假设则删除本节}}
````

---

## 模版二：WMS 现代微服务专用模版

````markdown
# 任务目标
在 WMS {{具体模块}} 新增 {{具体功能}}。
非目标（Non-Goals）：{{明确不改动的范围}}。

# 项目技术基线与架构红线（严禁触犯）
（佐证结论：{{逐项佐证结果；无法佐证的条款标注"基于指纹推断，待确认"}}）
- 技术栈：Java 8 + Spring Boot 2.7 + MapStruct + Lombok + Umi Max + React 18 + TS + Ant Design Pro
- 属性转换规范：**严禁手写繁琐的 Getter/Setter 赋值**，必须声明 MapStruct `*Convert.java` 转换器。
- 架构隔离：**严禁修改 `framework` 核心公共包**，所有扩展代码置于业务子模块。
- 前端格式规范：严格遵循 `.prettierrc` 实际配置与 ProTable 标准配置。

# 现有代码参考与关键切片
【样例开始 —— 演示用虚构数据，严禁直接输出，替换为本轮探查结果】
- 【控制层参考】[已探查]：`wms-all/wms/.../InboundNoticeController.java`
  ```java
  @PostMapping("/page")
  public Result<PageResult<InboundNoticeVO>> pageList(@Valid @RequestBody InboundNoticePageQueryDTO queryDTO) { ... }
  ```
- 【MapStruct 转换参考】[已探查]：`wms-all/wms/.../InboundNoticeConvert.java`
  ```java
  @Mapper(componentModel = "spring")
  public interface InboundNoticeConvert {
      InboundNoticeVO toVO(InboundNoticeDO entity);
  }
  ```
- 【前端页面参考】[已探查]：`wms-admin/src/pages/Inbound/Notice/index.tsx`（基于 `ProTable` 封装）
【样例结束】

# 数据模型与字段规范（数据来源：{{探查阶梯}}）
- 涉及实体：`{{Entity 名}}`（主表：`{{表名}}`），明细表：{{如有}}
- 关键字段：{{字段名（含义）}}
- 通用封装：查询入参继承 `PageQuery`，返回统一封装 `PageResult<T>`（以现存代码实际类路径为准）。

# 实施路径与断言式验收准则（DoD）
1. 编写 QueryDTO、VO 及 MapStruct 转换接口。
2. 编写 Service 分页逻辑与 Controller 路由。
3. 前端定义 TS 接口，完善 ProTable columns 及搜索表单联动。
4. **验收断言 (DoD)**：
   - [ ] {{正常路径断言，如：分页接口带筛选条件时准确返回过滤后的分页数据}}
   - [ ] {{边界断言，如：点击重置按钮，搜索条件清空并重新触发列表加载}}

# 假设与默认值
- {{假设及依据；无则删除本节}}
````

---

## 模版三：Orion / SWS 老旧系统专用模版

````markdown
# 任务目标
在 SWS/Orion {{具体模块}} 实现 {{具体业务改动}}。

# 🚨 致命架构红线与编译环境硬约束（触犯将导致项目损坏）
（佐证结论：{{逐项佐证结果；无法佐证的条款标注"基于指纹推断，待确认"}}）
- 🚨 **编码强制守则**：全工程源码文件（`.java`, `.js`, `.jsp`, `.html`, `.properties`）必须严格保持 GB2312 编码。严禁直接以 UTF-8 覆盖写入，防止中文损坏为乱码（U+FFFD）。修改必须采用二进制字节安全模式。
- 🚨 **JDK 1.6 语法禁忌**：项目运行于 JDK 1.6 环境。**绝对禁止使用**：
  * Lambda 表达式 (`->`)
  * Stream API (`.stream()`)
  * 泛型菱形操作符（`new ArrayList<>()` 必须显式声明 `new ArrayList<String>()`）
  * 匿名内部类访问的局部变量**必须显式声明 `final`**
- 架构体系：EJB + JSP 历史体系，测试使用 JUnit 3.8（`extends TestCase`）。

# 现有代码参考
【样例开始 —— 演示用虚构路径，严禁直接输出，替换为本轮探查结果】
- 【后端 EJB/Java 参考】[已探查]：`lib/sws_ierp_tra_new/src/com/shrj/ierp/tra/...`
- 【前端 JSP/JS 参考】[已探查]：`shrj/ierp/cn/subsys/tra/...`
- 【公共工具类参考】[已探查]：`lib/sws_framework_new/`（禁止修改公共基类签名）
【样例结束】

# 数据模型与业务规则（数据来源：{{探查阶梯}}）
- 涉及表 / 数据字典：`{{表名}}`
- 关键字段：{{字段名及类型}}

# 实施路径与验证要求
1. 后端按 JDK 1.6 规范修改对应 module 源码，编译输出到 `classes/`。
2. 前端在对应 `shrj/ierp/cn/subsys/` 下修改 JSP 与 JavaScript。
3. 验证要求：运行对应 JUnit 3.8 测试用例；用 `file --mime-encoding` 确认修改后文件编码仍为 `iso-8859-1` / `unknown-8bit`（即 GB2312），并抽查中文无乱码。

# 假设与默认值
- {{假设及依据；无则删除本节}}
````

---

## 模版四：缺陷修复（BugFix）与影响面分析专用模版

````markdown
# 任务目标（BugFix）
修复 {{模块名称}} 在 {{触发场景}} 下发生的 {{异常现象 / Bug 描述}}。

# 根因定位与直接改动点
- 目标文件 [已探查]：`{{路径}}`
- 目标方法：`{{类名#方法名(入参)}}`
- 问题根因：{{为什么产生 Bug，如 NPE、并发竞态、状态未校验、类型转换异常等}}

# 上下游影响面排查（Impact Analysis）
- 上游调用方（Callers）[已探查]：
  * `{{调用方 1 路径/方法}}`
  * `{{调用方 2 路径/方法}}`
- 潜在副作用与风险防范：{{修改是否影响其他依赖接口？向下兼容策略}}
- 共享依赖警示：{{若涉及公共基类/工具类：禁止修改公共基类签名，需做回归测试}}

# 修复方案与安全修改建议
1. {{核心修复代码切片设计（保持最小改动）}}
2. {{异常边界与防御性判空}}

# 验收断言 (DoD)
- [ ] 复现步骤验证：在触发 Bug 的边界条件下，接口正常响应或按预期抛出业务异常。
- [ ] 回归测试：上述列出的上游调用方功能不受任何影响。
- [ ] {{其他针对性断言}}

# 假设与默认值
- {{假设及依据；无则删除本节}}
````

---

## 模版五：通用兜底元模版 (Universal Fallback)

````markdown
# 任务目标
{{清晰提炼用户的业务目标与改造范围}}
非目标（Non-Goals）：{{明确不改动的范围}}。

# 项目技术基线与架构规范（基于项目画像）
- 技术栈与框架：{{如 Spring Boot / React / Go GORM 等，附佐证来源}}
- 必须遵循的规范：{{分层规范、命名规范、格式规范，来自 AGENTS.md / lint 配置等}}
- 核心禁忌：{{最小 Diff、禁止随意引入外部库等}}

# 现有代码参考（基于代码探查）
- 【入口/控制层】[已探查]：`{{真实文件路径}}`（附 3~5 行关键切片）
- 【业务/核心层】[已探查]：`{{真实文件路径}}`（附 3~5 行关键切片）
- 【前端/展示层】[已探查]：`{{真实文件路径}}`（附 3~5 行关键切片；纯后端任务可省略）

# 数据模型与字段规范（数据来源：{{探查阶梯}}）
- 涉及表/实体：`{{表名 / Entity 名}}`
- 关键字段：`{{字段 1（类型/枚举）}}`、`{{字段 2}}`

# 实施路径与断言式验收准则（DoD）
1. {{实施步骤 1}}
2. {{实施步骤 2}}
3. 验收断言：
   - [ ] {{正常路径断言}}
   - [ ] {{边界断言}}

# 假设与默认值
- {{假设及依据；无则删除本节}}
````
