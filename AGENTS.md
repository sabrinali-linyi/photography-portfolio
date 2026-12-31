# Guang Studio 维护指南

本文件适用于整个仓库。完整命令见 [README.md](README.md)。

## 开发

- 从最新的 `main` 创建任务分支，例如 `feature/gallery`。已有对应 PR 时继续使用该分支。不要直接推送到 `main`。
- `dist/` 包含需要手工维护的页面和资源，不能清空重建。英文页面在 `dist/`，中文页面在 `dist/zh/`。修改共享内容时同步检查两种语言，保留各自的相对路径。
- 自定义样式在 `dist/styles.css`。修改 Tailwind 输入或新增工具类时，按 README 重新生成并检查 `dist/output.css`，避免手改生成文件。
- 保持改动范围与任务一致。不要顺带提交 `node_modules/`、系统文件或本地凭据。

## 验证

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1 --directory dist`。浏览器中检查受影响的英文和中文页面，覆盖桌面和移动布局。重点检查语言切换、菜单、图片加载和相关链接。

`npm test` 是占位脚本。报告实际执行的检查及未验证的项目。提交前用 `git diff --cached` 检查暂存内容。

## 发布

**Feature branch → PR → main → Netlify 自动部署**

- 推送任务分支，在 `sabrinali-linyi/photography-portfolio` 创建以 `main` 为目标的 PR。不要向上游模板仓库提 PR。
- 在 PR 中说明变更范围和验证结果。检查 Netlify Deploy Preview，界面改动附预览链接或截图。
- 合并会发布至 [guangstudio.art](https://guangstudio.art)。只有任务包含上线授权时才合并。合并后核对 Netlify 的 Published 提交与合并提交，并复查线上页面。若部署失败，报告失败步骤和日志链接。
