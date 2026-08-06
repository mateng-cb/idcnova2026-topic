# IDCNOVA 专题静态页

历届 IDCC 数据中心国际合作大会等专题的纯静态 HTML 站点。

## 目录结构

- `index.html` / `index_en.html` — 主站首页
- `20200313/`、`20201027/`、`202210/`、`202310/`、`202410/` — 各届专题页

## Cloudflare Pages 部署

| 配置项 | 值 |
| --- | --- |
| 框架预设 | **无**（None） |
| 构建命令 | （留空） |
| 构建输出目录 | `/` |
| 根目录 | `/` |

无需 Node.js 版本、无需 `nodejs_compat` 兼容性标志。

连接 GitHub 仓库 `mateng-cb/idcnova2026-topic` 后，推送 `main` 分支即可自动部署。
