# AI Summary - 智能网页摘要 Chrome 扩展

> 一键 AI 总结任意网页内容，支持中英文自动识别。

## ✨ 功能特性

- **一键摘要** — 点击图标或快捷键，秒级生成网页摘要
- **中英文自动识别** — 自动检测语言，用原文语言输出
- **三种摘要长度** — 简短(~100字) / 标准(~300字) / 详细(~600字)
- **历史记录** — 自动保存最近50条摘要
- **导出 Markdown** — 一键导出为 .md 文件
- **快捷键** — `Ctrl+Shift+S` (Mac: `Cmd+Shift+S`)

## 🚀 安装方法

### 开发者模式安装

1. 打开 Chrome，地址栏输入 `chrome://extensions/`
2. 右上角开启「开发者模式」
3. 点击「加载已解压的扩展程序」
4. 选择 `ai-summary-ext` 文件夹
5. 扩展图标出现在工具栏，安装完成！

### 配置 API Key

1. 点击扩展图标，点右上角 ⚙️ 设置
2. 输入你的 DeepSeek API Key
   - 从 [platform.deepseek.com](https://platform.deepseek.com/api_keys) 获取
   - DeepSeek API 价格极低，几乎可以忽略不计
3. 保存设置，开始使用

## 📖 使用方法

1. 打开任意网页
2. 点击工具栏的 AI Summary 图标（或按 `Ctrl+Shift+S`）
3. 选择摘要长度（简短/标准/详细）
4. 点击「✨ 一键摘要」
5. 等待几秒，摘要生成完毕
6. 可复制、导出 Markdown、或查看历史记录

## 💰 定价

| 版本 | 价格 | 功能 |
|------|------|------|
| 免费版 | $0 | 每天 5 次摘要 |
| Pro 版 | $3.99/月 | 无限次摘要 |

## 🏗️ 技术栈

- Chrome Manifest V3
- 纯 JavaScript（零依赖）
- DeepSeek API (deepseek-chat)
- Content Script 智能正文提取

## 📁 项目结构

```
ai-summary-ext/
├── manifest.json      # 扩展配置
├── popup.html         # 弹窗界面
├── popup.css          # 样式
├── popup.js           # 弹窗逻辑
├── content.js         # 网页正文提取
├── background.js      # 后台服务（API调用、用量管理）
├── icons/             # 扩展图标
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── README.md
```

## 📝 更新日志

### v1.0.0
- 初始版本
- 一键摘要、三种长度、历史记录、Markdown 导出
- 快捷键支持
