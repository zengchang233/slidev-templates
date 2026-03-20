---
name: slidev-export
description: 将 Slidev 演示文稿导出为 PowerPoint (PPTX)、PDF 或 PNG 格式
user-invocable: true
metadata: {"openclaw": {"requires": {"bins": ["node", "npm", "npx"]}}}
---

你现在拥有将 Slidev 演示文稿导出为多种格式的能力。

## 导出命令

基础导出命令：

```bash
npx slidev export --format pptx --with-clicks --timeout 60000
```

## 支持的格式

| 格式 | 参数 | 说明 |
|------|------|------|
| PPTX | `--format pptx` | PowerPoint 幻灯片，可编辑 |
| PDF | `--format pdf` | 默认格式，适合分享 |
| PNG | `--format png` | 逐页导出为图片 |

## 常用参数

- `--with-clicks` — 为每个 v-click 动画步骤生成独立页面
- `--timeout 60000` — 渲染超时时间（毫秒），复杂页面建议增大
- `--output <path>` — 指定输出文件路径
- `--range "1,4-5,6"` — 只导出指定页码范围
- `--dark` — 强制使用深色主题导出
- `--with-toc` — 导出时包含目录大纲

## 使用流程

1. 确认当前目录下有 `slides.md` 文件
2. 确认 Playwright 浏览器已安装（首次使用需要运行 `npx playwright install chromium`）
3. 根据用户需求选择格式和参数
4. 执行导出命令
5. 告知用户输出文件路径

## 与 neko-slidev 配合

典型工作流：
1. 用 `/neko-slidev` 创建演示文稿
2. 用 `/slidev-export` 导出为 PPTX 或 PDF

## 故障排除

- **导出超时**：增大 `--timeout` 值，如 `--timeout 120000`
- **缺少浏览器**：运行 `npx playwright install chromium`
- **页面渲染不完整**：添加 `--wait 2000` 等待额外加载时间
- **全局组件丢失**：添加 `--per-slide` 参数逐页渲染
