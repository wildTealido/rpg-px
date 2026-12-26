# RPG px

> © 2026 Tealido · https://www.tealido.net

零下载、断网可用的像素 RPG / 探索解谜 / 步行模拟游戏制作站。Mac / Windows 浏览器打开即可使用（默认 `320×180` 2× 像素场景 + `640×360` 1× 原生高清中文 UI）。

## 部署到 GitHub Pages + 自定义域名 www.tealido.net

### 1. 上传文件
新建公开仓库（例如 `rpg-px`），把以下文件上传到仓库根目录：

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全站合并单文件（必需） |
| `CNAME` | 内容为 `www.tealido.net`（可选，在 Settings 里填域名也会自动生成） |
| `.nojekyll` | 关闭 Jekyll 处理（可选） |
| `LICENSE` | MIT 许可，Copyright (c) 2026 Tealido |

### 2. 开启 Pages
`Settings → Pages → Build and deployment`：Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)` → Save。
`Custom domain` 填 `www.tealido.net` → Save，DNS 检查通过后勾选 `Enforce HTTPS`。

### 3. 阿里云 DNS 解析
| 记录类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| CNAME | `www` | `<你的GitHub用户名>.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

## 许可
MIT License · Copyright (c) 2026 Tealido（见 `LICENSE`）。
