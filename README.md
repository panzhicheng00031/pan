# 行程小助手（AI 旅行行程规划 · GitHub Pages 静态版）

面向自由行游客的 AI 行程规划演示网站，可直接通过 GitHub Pages 打开使用，也可双击 `index.html` 在本地浏览器运行。零依赖、无需安装 Node.js、无需 API Key。

> **AI 生成内容仅供参考，出行前请以官方信息为准。**

## 打开方式

- 本地：直接双击 `index.html`；或 `python3 -m http.server 8080` 后访问 http://localhost:8080
- GitHub Pages：仓库 `Settings → Pages → Build and deployment`，Source 选 `Deploy from a branch`，Branch 选 `main / (root)`，保存后访问 `https://<用户名>.github.io/<仓库名>/`

## 功能

| 模块 | 说明 |
| --- | --- |
| 行程规划 | 填写目的地、天数、预算、同行人员和自然语言偏好，生成结构化每日行程 |
| 偏好匹配 | 识别「带老人不要太赶」「美食优先」「文化优先」「自然风光」「省钱穷游」「亲子友好」等描述并落实到安排 |
| 每日卡片 | 上午、下午、晚上、交通建议、预算提示、注意事项 |
| 交互 | 一键复制纯文本、重新生成（切换不同组合）、填入示例、清空 |
| 数据存储 | 表单、最近结果与调用记录保存在浏览器 localStorage |
| 提示词模板 | 展示完整后端版系统提示词与用户模板 |
| 调用记录 | 记录本地生成时间、目的地、天数、预算、偏好摘要与耗时 |

## 目录结构

```
.
├── index.html           # 完整单文件应用（HTML + CSS + 原生 JavaScript）
├── .nojekyll            # 跳过 GitHub Pages 的 Jekyll 处理
├── README.md            # 本说明
└── SOURCE_CODE(2).md    # 完整 Next.js + TypeScript + Tailwind + DeepSeek 后端项目源码打包
```

## 静态版与完整后端版的区别

本页是**纯前端本地演示版**：不联网、不调用大模型，依据内置目的地知识库与偏好规则生成示例行程，因此永远不会产生 API 费用，也不会泄露密钥。

`SOURCE_CODE(2).md` 收录的是课程设计完整项目（39 个文件）的源码打包，使用 Next.js 14 App Router + TypeScript + Tailwind CSS + DeepSeek OpenAI 兼容接口，具备服务端 API Key 保护、输入校验、限流、JSON 审计日志、管理页等能力。配置 `DEEPSEEK_API_KEY` 后即可切换到真实大模型推理。

## 验收要点

1. 点击「填入示例」→「生成行程」，得到 3 天结构化行程与免责声明；
2. 修改偏好为「美食优先」与「文化优先，不要太赶」，对比输出差异；
3. 留空目的地提交，应显示逐字段错误提示；
4. 点击「复制行程」「重新生成」，查看调用记录新增；
5. 刷新页面，表单与最近一次结果自动恢复。
