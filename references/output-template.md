# 提示词输出标准模版库 (Output Template Suite v2.0)

本文件定义了通用提示词架构智能体（Prompt Agent）针对三大核心工程（SaaS/FTM、WMS、Orion）以及 BugFix 和通用场景的标准交付产物。

---

## 模版一：SaaS / FTM 4层架构专用模版（针对 saas/workspace）

```markdown
# 任务目标
在 FTM [具体模块，如: 销售订单] 实现 [具体业务动作，如: 勾选单据批量审批与状态流转]。

# 项目技术基线与架构红线（严禁触犯）
- 技术栈：Java 8 + Spring + JdbcTemplate + Postgres + jQuery 原生 (IIFE)
- 架构硬约束：严格保持 4 层单体架构（`Controller -> Interface -> InterfaceImpl -> JdbcTemplate/UtilInterface`）。Controller 仅做薄层参数转发，严禁引入新架构层。
- 前端硬约束：严格遵守 `swModel["模块"]` 与 `(function(){ ... })()` IIFE 规范，使用 `$.ajax` 与 `searchtoolbarCreate`，**严禁引入 Vue/React**。
- 修改原则：**严格遵守最小 Diff 原则**，严禁顺手重构无关代码或重命名已有变量。

# 现有代码参考与关键切片（基于精准代码探查）
- 【控制层参考】：`sw.saas.ftm.controller.OrderSaleController.java`
  ```java
  @RequestMapping(FUNC_PATH)
  public ResultObject audit(@RequestParam Map<String, Object> params) {
      return ResultObject.wrapData(orderSaleInterface.audit(params));
  }
  ```
- 【业务层参考】：`sw.saas.ftm.service.impl.OrderSaleInterfaceImpl.java`
  ```java
  @Transactional
  public int batchAudit(List<String> ids, int targetStatus) {
      // 状态校验与 utilInterface 参数化执行
  }
  ```
- 【前端参考】：`sw.saas.ftm.web/src/main/resources/static/public/saas/ftm/model/ordersale/ordersale.js`
  ```javascript
  swModel["ordersale"] = (function() {
      // searchtoolbarCreate 注册按钮及 $.ajax 调用
  })();
  ```

# 数据模型与字段规范（基于 Postgres MCP / SQL 探查）
- 涉及表：`ftm_order_sale_head`
- 关键字段：
  * `id` (VARCHAR/BIGINT, 主键)
  * `audit_status` (INT: 0-草稿, 1-审批中, 2-已通过, 3-已驳回)
  * `audit_user_id` (VARCHAR), `audit_time` (TIMESTAMP), `audit_remark` (VARCHAR)
- SQL 规范：必须使用参数化查询，严禁 SQL 拼接。

# 实施路径与断言式验收准则（DoD）
1. **后端实现**：在 Interface 及 InterfaceImpl 中新增 `batchAudit` 方法，增加 `@Transactional` 事务保护与状态前置校验。
2. **前端实现**：在 ordersale.js 的工具栏配置中注册“批量审批”按钮，获取选中的单据 ID 数组并异步提交。
3. **验收断言 (DoD)**：
   - [ ] 勾选单据且状态为“审批中”时，调用成功并更新状态为 2，列表刷新。
   - [ ] 包含非审批中状态单据时，中断并弹出中文友好错误提示（不产生脏数据）。
```

---

## 模版二：WMS 现代微服务专用模版（针对 wms）

```markdown
# 任务目标
在 WMS [具体模块，如: 入库管理] 新增 [如: 入库通知单多条件筛选与明细分页查询接口及管理页面]。

# 项目技术基线与架构红线（严禁触犯）
- 技术栈：Java 8 + Spring Boot 2.7 + MapStruct + Lombok + Umi Max + React 18 + TS + Ant Design Pro
- 属性转换规范：**严禁手写繁琐的 Getter/Setter 赋值**，必须声明 MapStruct `*Convert.java` 转换器。
- 架构隔离：**严禁修改 `framework` 核心公共包**，所有扩展代码置于业务子模块中。
- 前端格式规范：严格遵循 2 空格缩进、单引号、无分号 Prettier 规范与 ProTable 标准配置。

# 现有代码参考与关键切片
- 【控制层参考】：`wms-all/wms/.../InboundNoticeController.java`
  ```java
  @PostMapping("/page")
  public Result<PageResult<InboundNoticeVO>> pageList(@Valid @RequestBody InboundNoticePageQueryDTO queryDTO) { ... }
  ```
- 【MapStruct 转换参考】：`wms-all/wms/.../InboundNoticeConvert.java`
  ```java
  @Mapper(componentModel = "spring")
  public interface InboundNoticeConvert {
      InboundNoticeConvert INSTANCE = Mappers.getMapper(InboundNoticeConvert.class);
      InboundNoticeVO toVO(InboundNoticeDO entity);
  }
  ```
- 【前端页面参考】：`wms-admin/src/pages/Inbound/Notice/index.tsx` (基于 `ProTable` 封装)

# 数据模型与字段规范
- 涉及实体：`InboundNoticeDO` (主表: `wms_inbound_notice_head`), `InboundNoticeDetailDO` (明细表)
- 关键字段：`notice_no` (单号), `owner_id` (货主), `status` (状态枚举)
- 通用封装：查询入参继承自 `PageQuery`，返回统一封装为 `PageResult<T>`。

# 实施路径与断言式验收准则（DoD）
1. 编写 QueryDTO、VO 及 MapStruct 转换接口。
2. 编写 Service 分页逻辑与 Controller 路由。
3. 前端定义 TS 接口，完善 ProTable columns 及搜索表单联动。
4. **验收断言 (DoD)**：
   - [ ] 分页接口入参带货主与状态时，准确返回过滤后的分页数据。
   - [ ] 前端点击重置按钮，搜索条件清空并重新触发列表加载。
```

---

## 模版三：Orion / SWS 老旧系统专用模版（针对 sws-app-new）

```markdown
# 任务目标
在 SWS/Orion [具体模块，如: 运单管理] 实现 [具体业务改动]。

# 🚨 致命架构红线与编译环境硬约束（触犯将导致项目损坏）
- 🚨 **编码强制守则**：全工程所有源码文件（`.java`, `.js`, `.jsp`, `.html`, `.properties`）**必须严格使用 GB2312 编码**。严禁直接以 UTF-8 覆盖写入，防止中文破坏为乱码（U+FFFD）。修改时必须采用二进制字节安全模式。
- 🚨 **JDK 1.6 语法禁忌**：项目运行于 JDK 1.6 环境。**绝对禁止使用**：
  * Lambda 表达式 (`->`)
  * Stream API (`.stream()`)
  * 泛型菱形操作符 (`new ArrayList<>()` 必须显式声明 `new ArrayList<String>()`)
  * 匿名内部类访问的局部变量**必须显式声明 `final`**。
- 架构体系：EJB + JSP 历史体系，测试使用 JUnit 3.8 (`extends TestCase`)。

# 现有代码参考
- 【后端 EJB/Java 参考】：`lib/sws_ierp_tra_new/src/com/shrj/ierp/tra/...`
- 【前端 JSP/JS 参考】：`shrj/ierp/cn/subsys/tra/...`
- 【公共工具类参考】：`lib/sws_framework_new/`

# 数据模型与业务规则
- 涉及数据结构 / 表：`[历史表名 / 数据字典]`
- 关键字段定义与兼容性处理：`[字段名及类型]`

# 实施路径与验证要求
1. 后端按 JDK 1.6 规范修改对应 module 源码，编译输出到 `classes/`。
2. 前端在对应 `shrj/ierp/cn/subsys/` 下修改 JSP 与 JavaScript。
3. 验证要求：运行对应 JUnit 3.8 测试用例，使用 `file --mime-encoding` 确认修改后的文件编码保持为 `iso-8859-1` / `gb2312`。
```

---

## 模版四：缺陷修复（BugFix）与影响面分析专用模版

```markdown
# 任务目标（BugFix）
修复 [模块名称] 在 [触发场景] 下发生的 [异常现象 / Bug 描述]。

# 根因定位与直接改动点
- 目标文件：`[绝对路径 / 相对路径]`
- 目标方法：`[类名#方法名(入参)]`
- 问题根因：[说明为什么会产生 Bug，如 NPE、并发竞态、状态未校验等]

# 上下游影响面排查（Impact Analysis）
- 上游调用方（Callers）：
  * `[调用方 1 路径/方法]`
  * `[调用方 2 路径/方法]`
- 潜在副作用与风险防范：[修改后是否会影响其他依赖接口？如何做向下兼容？]

# 修复方案与安全修改建议
1. 核心修复代码切片设计（保持最小改动）。
2. 异常边界与防御性判空。

# 验收断言 (DoD)
- [ ] 复现步骤验证：在触发 Bug 的边界条件下，接口正常响应或按预期抛出业务异常。
- [ ] 回归测试：上述列出的上游调用方功能不受任何影响。
```

---

## 模版五：通用兜底元模版 (Universal Fallback)

```markdown
# 任务目标
[清晰提炼用户的业务目标与改造范围]

# 项目技术基线与架构规范（基于项目画像）
- 技术栈与框架：[如 Spring Boot / React / Go GORM 等]
- 必须遵循的规范：[分层规范、命名规范、格式规范]
- 核心禁忌：[保持最小 Diff、禁止随意引入外部库]

# 现有代码参考（基于代码探查）
- 【入口/控制层】：`[真实文件路径]` (附 3~5 行关键切片)
- 【业务/核心层】：`[真实文件路径]` (附 3~5 行关键切片)
- 【前端/展示层】：`[真实文件路径]` (附 3~5 行关键切片)

# 数据模型与字段规范
- 涉及表/实体：`[表名 / Entity 名]`
- 关键字段：`[字段 1 (类型/枚举)]`, `[字段 2]`

# 实施路径与断言式验收准则（DoD）
1. 实现步骤 1
2. 实现步骤 2
3. 验收断言清单
```
