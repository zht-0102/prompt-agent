# 端到端示例：新增功能类（SaaS / FTM 场景）

> ⚠️ **演示样例声明**：本文件中的项目、路径、类名、表名与字段全部为**演示用虚构数据**，仅用于展示标准执行流程与输出格式、信息密度。**严禁将其中的路径、切片、字段直接抄入真实输出。**

---

## 输入需求

> "在出库管理模块给波次单加一个批量关闭功能"

## 阶段 1：指纹识别

- 根目录扫描命中数十个平铺 `sw.saas.*` 目录 → **SaaS/FTM 画像**，加载 `references/fingerprints/saas-ftm.md`。
- 默认假设佐证：
  - 抽查 `sw.saas.outbound.controller`，确认 controller / interface / service 4 层结构 → 4 层红线成立 ✓
  - 抽查 `sw.saas.outbound.web/.../model/wave/wave.js`，确认 `(function(){...})()` + `swModel["wave"]` → 前端红线成立 ✓

## 阶段 1.5：需求澄清（ask_question 一次性 2 问）

1. 哪些状态的波次单允许批量关闭？→ 用户答：**仅"已完成作业"状态（status=3）**。
2. 勾选包含不可关闭单据时，全部失败还是跳过？→ 用户答：**全部失败并提示**。

## 阶段 2：定向探查（分支 A，共 6 次工具调用）

- 关键词：名词 `WaveOrder`，动词 `BatchClose`。
- 标杆实现定位：`sw.saas.outbound.controller.WaveOrderController`（现有 `audit` 方法作为批量操作范本）。
- 调用链：`WaveOrderController -> WaveOrderInterface -> WaveOrderInterfaceImpl`。
- 前端范本：`wave.js` 中 `searchtoolbarCreate` 注册"审核"按钮的写法。

## 阶段 3：数据探查（命中阶梯 1）

- Postgres MCP 只读查询字典，确认：
  - 表 `out_wave_order`，主键 `id`（BIGINT）
  - `status`（INT：0-创建, 1-作业中, 2-暂停, 3-已完成, 9-已关闭）

## 阶段 4：合成（模板一）与自检

- 自检：无捏造 ✓ 无样例残留 ✓ 无 `{{}}` 残留 ✓ 模板匹配 ✓ 假设已写入 ✓
- 最终输出：

````markdown
# 任务目标
在出库管理（outbound）模块实现"波次单勾选批量关闭"功能。
非目标（Non-Goals）：不改动波次单创建、作业、暂停等其他状态流转逻辑。

# 项目技术基线与架构红线（严禁触犯）
（佐证结论：4 层结构与前端 IIFE 规范均已抽查确认）
- 技术栈：Java 8 + Spring + JdbcTemplate + Postgres + jQuery 原生 (IIFE)
- 架构硬约束：严格保持 4 层架构（`Controller -> Interface -> InterfaceImpl -> JdbcTemplate/UtilInterface`），Controller 仅做薄层参数转发。
- 前端硬约束：维持 `swModel["wave"]` 与 IIFE 规范，使用 `$.ajax` 与 `searchtoolbarCreate`，严禁引入 Vue/React。
- 修改原则：最小 Diff，严禁顺手重构无关代码。
- SQL 规范：必须参数化查询，严禁拼接。

# 现有代码参考与关键切片
- 【控制层参考】[已探查]：`sw.saas.outbound.controller.WaveOrderController`
  ```java
  @RequestMapping(FUNC_PATH)
  public ResultObject audit(@RequestParam Map<String, Object> params) {
      return ResultObject.wrapData(waveOrderInterface.audit(params));
  }
  ```
- 【前端参考】[已探查]：`sw.saas.outbound.web/.../model/wave/wave.js`
  ```javascript
  swModel["wave"] = (function() {
      // searchtoolbarCreate 注册按钮及 $.ajax 调用
  })();
  ```

# 数据模型与字段规范（数据来源：阶梯 1，Postgres MCP 只读查询）
- 涉及表：`out_wave_order`
- 关键字段：
  * `id`（BIGINT，主键）
  * `status`（INT：0-创建, 1-作业中, 2-暂停, 3-已完成, 9-已关闭）

# 实施路径与断言式验收准则（DoD）
1. 后端：在 `WaveOrderInterface` / `WaveOrderInterfaceImpl` 新增 `batchClose` 方法，`@Transactional` 事务保护，前置校验全部单据 `status=3` 方可关闭（置为 9）。
2. 前端：在 `wave.js` 工具栏配置注册"批量关闭"按钮，获取选中单据 ID 数组经 `$.ajax` 提交。
3. 验收断言：
   - [ ] 勾选单据全部为"已完成"时，调用成功，状态置为 9，列表刷新。
   - [ ] 勾选包含非"已完成"单据时，整体中断并弹出中文友好错误提示，数据库无脏数据。

# 假设与默认值
- 批量关闭即 status 3 → 9 直接流转，无二次确认弹窗（用户澄清答复）。
- 采用"全部失败"策略而非"跳过有效项"（用户澄清答复）。

# Downstream AI 行为守则
- 最小 Diff；不重命名既有变量；SQL 一律参数化；禁止引入新架构层。
````
