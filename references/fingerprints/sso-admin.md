# 工程指纹：SSO 管理后台

## 匹配特征

- 目标目录名为 `sso-admin`，存在 `src/`、`package.json`、`pnpm-lock.yaml` 和 Umi 配置。
- 项目包含登录、门户外壳、iframe 或 `postMessage` 相关页面/组件。

## 默认假设与佐证方法

| 默认假设 | 佐证方法 |
| :--- | :--- |
| React 18 + Umi Max | 读取目标目录 `package.json` |
| API 请求使用项目统一 request 封装 | 抽查 `src/services/`、`src/utils/` 和目标页面 |
| 构建与依赖使用 pnpm | 检查 `pnpm-lock.yaml` 和 `package.json` scripts |

## 红线

- 🚨 不得修改生成的 `src/.umi/`、`src/.umi-production/`。
- 🚨 涉及 auth、iframe、proxy 或 `postMessage` 时，必须纳入影响面分析和浏览器验证。
- 🚨 API 请求应遵循现有 `GatewayRoute` 和统一 request 封装，不并行引入新的客户端。
- 🚨 不得把 MDM 或 WMS 页面规则直接套用到 SSO 外壳。

## 探查目录映射

| 方向 | 位置 |
| :--- | :--- |
| 登录与外壳 | `src/layouts/`、`src/pages/`、`src/components/` |
| API | `src/services/`、`src/utils/` |
| 状态与类型 | `src/models/`、`src/types/`、`src/constants/` |
| 配置 | `config/`、`package.json`、proxy 配置 |

## 交付备注

- 涉及认证、iframe 或跨窗口通信时，DoD 至少包含 lint、匹配环境构建、控制台检查和关键路由手动验证。
