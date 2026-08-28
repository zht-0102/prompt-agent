# 工程指纹：WMS 管理后台

## 匹配特征
- 目标目录名为 `wms-admin`，存在 `src/pages/`、`package.json` 和 `.prettierrc.js`
- 依赖中出现 React、Umi Max 或 Ant Design

## 默认假设与佐证方法

| 默认假设 | 佐证方法 |
| :--- | :--- |
| React 18 + Umi Max + TypeScript | 读取目标目录 `package.json` |
| 2 空格、单引号、无分号、100 字符 | 读取目标目录 `.prettierrc.js`，以实际配置为准 |
| 页面请求与页面状态分离 | 抽查目标页面旁的 `service.ts`、`model.ts` 或同类现存结构 |
| 项目使用 pnpm | 检查 `pnpm-lock.yaml` 和 `package.json` scripts |

## 红线

- 🚨 不得修改生成的 `src/.umi/`、`src/.umi-production/`。
- 🚨 页面、请求封装、状态管理和组件组织必须遵循当前页面附近的现存模式。
- 🚨 不得把后端项目的 Java / DTO / MapStruct 规则直接套用到前端。
- 🚨 格式化规则以当前项目 `.prettierrc.js` 和 ESLint 配置为准，不使用其他管理后台的默认值。

## 探查目录映射

| 方向 | 位置 |
| :--- | :--- |
| 页面 | `src/pages/<模块>/` |
| 请求 | 页面附近的 `service.ts`，或目标项目现有 `services/` / `api/` |
| 状态 | 页面附近的 `model.ts`、`models/` 或现有 hooks |
| 配置 | `config/`、`package.json`、`.prettierrc.js` |

## 交付备注

- UI 需求需要同时提取页面入口、请求方法、表格/表单组件和权限/路由配置的真实路径。
- 没有测试脚本时，DoD 至少包含项目 lint、对应环境构建和受影响页面的手动验证。
