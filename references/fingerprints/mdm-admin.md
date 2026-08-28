# 工程指纹：MDM 管理后台

## 匹配特征

- 目标目录名为 `mdm-admin`，存在 `src/`、`package.json`、`pnpm-lock.yaml` 和 `.prettierrc.js`。
- 依赖中出现 React、Umi Max 或 Ant Design。

## 默认假设与佐证方法

| 默认假设 | 佐证方法 |
| :--- | :--- |
| React + Umi Max + TypeScript | 读取目标目录 `package.json` |
| 格式化规则由项目配置决定 | 读取 `.prettierrc.js`，不得套用其他后台的规则 |
| 项目使用 pnpm | 检查 `pnpm-lock.yaml` 和 `package.json` scripts |

## 红线

- 🚨 不得修改生成的 `src/.umi/`、`src/.umi-production/`。
- 🚨 API、页面状态和组件组织必须以 MDM 目标页面附近的现存实现为准。
- 🚨 不得把 `wms-admin` 或 `sso-admin` 的依赖版本、页面封装和样式规则当作 MDM 事实。
- 🚨 不得在客户端配置中新增凭据或环境敏感值。

## 探查目录映射

| 方向 | 位置 |
| :--- | :--- |
| 页面 | `src/pages/<模块>/` |
| 请求与状态 | `src/services/`、页面附近 `service.ts`、`src/models/` |
| 公共组件 | `src/components/`、`src/hooks/`、`src/utils/` |
| 配置 | `config/`、`package.json`、`.prettierrc.js` |

## 交付备注

- 先确认实际页面路由和 API 封装，再输出前端改动锚点。
- 没有测试脚本时，DoD 至少包含 lint、匹配环境构建和受影响页面的手动验证。
