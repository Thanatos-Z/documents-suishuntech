# BetterRouter 文档站

BetterRouter API 的静态文档站，使用原生 HTML、CSS 和 JavaScript 编写，无构建步骤和运行时依赖。

## 项目信息

- 仓库：`Thanatos-Z/documents-suishuntech`
- 生产分支：`main`
- 线上地址：<https://docs.betterrouter.cloud>
- 托管：Cloudflare Workers 静态站
- 项目名：`documents-suishuntech`
- 根目录：`/`
- 构建命令：无
- 部署命令：`npx wrangler deploy`

推送到 `main` 后会由 Cloudflare 自动部署。

## 文件结构

| 文件 | 用途 |
| --- | --- |
| `index.html` | 文档页面、样式和交互逻辑 |
| `logo-32.png` | 浏览器 favicon 和侧栏图标 |
| `logo-180.png` | Apple touch icon |
| `logo-512.png` | 高分辨率站点图标 |

图标文件保留原始图案，圆角外为透明像素。

## 本地预览

在仓库根目录运行：

```sh
python3 -m http.server 4173
```

然后打开 <http://127.0.0.1:4173>。无需安装依赖。

## 更新文档内容

页面内容直接编辑 `index.html`。页面包含快速开始、OpenAI、Anthropic 和 Gemini 协议示例、图片理解/生成/编辑说明、错误处理和常见问题。

新增章节时，为标题添加唯一的 `id`，并在侧栏目录中加入对应锚点。协议和图片接口示例会按 `h3` 标题自动折叠；代码高亮目前覆盖 Bash/curl、JSON 和 Python。

示例中的 API key 必须使用占位符，不要写入真实密钥。模型名称、路由和权限说明以控制台实际配置为准。
