# 端到端示例：缺陷修复类（WMS 场景）

> ⚠️ **演示样例声明**：本文件中的项目、路径、类名与字段全部为**演示用虚构数据**，仅用于展示标准执行流程与输出格式、信息密度。**严禁将其中的路径、切片、字段直接抄入真实输出。**

---

## 输入需求

> "WMS 入库通知单列表页按'通知单号'模糊查询时报 500，帮我修一下"

## 阶段 1：指纹识别

- 根目录命中 `wms-all/` 与 `wms-admin/` → **WMS 画像**，加载 `references/fingerprints/wms.md`。
- 默认假设佐证：
  - `pom.xml` 确认 Spring Boot 2.7、MapStruct 依赖 ✓
  - `wms-admin/package.json` 确认 Umi Max + React 18 ✓

## 阶段 1.5：需求澄清

- 需求已含明确复现路径（页面 + 触发条件 + 现象），无歧义，**跳过本阶段**。

## 阶段 2：定向探查（分支 B，共 5 次工具调用）

1. **定位**：前端页面请求 `/inbound/notice/page` → 后端 `InboundNoticeController#pageList`。
2. **根因**：`InboundNoticeServiceImpl#buildQuery` 中对 `noticeNo` 直接拼接 `LIKE '%' + noticeNo + '%'` 进 SQL，单引号等特殊字符导致语法异常；且未走参数化。
3. **影响面（callers 追溯）**：`buildQuery` 仅被 `pageList` 调用；`pageList` 上游为列表页与导出接口 `exportList` → **导出接口同样受影响，需一并回归**。

## 阶段 3：数据探查（命中阶梯 3）

- 实体 `InboundNoticeDO` 反推：`notice_no`（VARCHAR(32)），主表 `wms_inbound_notice_head`。

## 阶段 4：合成（模板四）与自检

- 自检：无捏造 ✓ 无样例残留 ✓ 无 `{{}}` 残留 ✓ 模板匹配（BugFix）✓
- 最终输出：

````markdown
# 任务目标（BugFix）
修复 WMS 入库通知单列表页在"通知单号"模糊查询含特殊字符时返回 500 的缺陷。

# 根因定位与直接改动点
- 目标文件 [已探查]：`wms-all/wms/.../InboundNoticeServiceImpl.java`
- 目标方法：`InboundNoticeServiceImpl#buildQuery(InboundNoticePageQueryDTO)`
- 问题根因：`noticeNo` 以字符串拼接方式进入 `LIKE` 条件，未参数化；特殊字符导致 SQL 语法异常并向上抛为 500。

# 上下游影响面排查（Impact Analysis）
- 上游调用方（Callers）[已探查]：
  * `InboundNoticeController#pageList`（列表页 `/inbound/notice/page`）
  * `InboundNoticeController#exportList`（导出）
- 潜在副作用与风险防范：`buildQuery` 为两接口共用，修复需保证列表与导出的过滤行为一致；不做签名变更，仅改内部实现，向下兼容。

# 修复方案与安全修改建议
1. 将 `noticeNo` 的 LIKE 条件改为参数化写法（以项目现存 QueryWrapper / 参数绑定用法为准），最小改动，不重构其他条件。
2. 对 `noticeNo` 做判空与空白串防御：为空时不追加该条件。

# 验收断言 (DoD)
- [ ] 复现步骤验证：单号条件输入含 `'`、`%`、`_` 的字符串，接口正常返回（可为空结果），不再 500。
- [ ] 回归测试：列表页常规查询与导出接口结果与原行为一致。

# Downstream AI 行为守则
- 最小 Diff；禁止修改 `framework` 公共包；参数化替代拼接，不得引入新的 SQL 工具类。
````
