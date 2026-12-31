# Guang Studio 摄影网站

[线上官网](https://guangstudio.art) · [部署记录](https://app.netlify.com/projects/cute-puppy-f68032/deploys)

**Feature branch → PR → main → Netlify 自动部署**

`main` 是生产分支。请从最新的 `main` 创建分支，先预览再合并。旧分支 `phase2` 已合入 `main`。

## 本地开发

首次下载需要 Git。用 Python 3 启动本地服务器即可预览现有页面，无需安装 npm 依赖。

```bash
git clone https://github.com/sabrinali-linyi/photography-portfolio.git
cd photography-portfolio
git switch -c feature/update-portfolio
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

打开 [英文首页](http://127.0.0.1:8000/) 和 [中文首页](http://127.0.0.1:8000/zh/)。修改后刷新浏览器，按 Ctrl+C 停止服务器。也可以用 VS Code Live Server 将 `dist/` 作为站点根目录。

已有本地仓库时，每次开发前在仓库根目录运行以下命令，并为新任务换一个分支名。

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/update-contact
```

## 修改位置

| 内容 | 文件 |
| --- | --- |
| 英文页面 | `dist/index.html`、`portfolio.html`、`about_me.html`、`contact.html`，均位于 `dist/` |
| 中文页面 | `dist/zh/` 下对应的同名文件 |
| 交互 | `dist/language-toggle.js`、`dist/menu.js`、`dist/categories.js` |
| 样式 | 自定义样式见 `dist/styles.css`，Tailwind 输入见 `src/input.css` |

更换照片时检查两种语言页面的图片地址、相对路径和替代文字。只修改文案、图片或已有样式时可以跳过下面的 Tailwind 步骤。

### 需要生成 Tailwind 样式时

新增 Tailwind 工具类或修改输入样式时，安装 Node.js 和 npm，在仓库根目录另开终端运行以下命令。项目使用 Tailwind 3 格式的配置，CLI 未直接列在 `package.json` 中。

```bash
npm install --no-save --package-lock=false tailwindcss@3
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

检查生成的 CSS 差异，确认原有布局和图片正常，再一并提交 `dist/output.css`。仓库历史中包含部分 `node_modules/` 文件，请按文件暂存，避免提交依赖变化。

## 提交与发布

1. 检查桌面和手机布局、中英文切换、导航、作品集图片与联系方式。仓库没有配置自动化测试。
2. 提交本次修改。以下示例适用于更新两种语言的作品集页面，请按实际改动替换文件名。

   ```bash
   git status --short
   git add dist/portfolio.html dist/zh/portfolio.html
   git diff --cached
   git commit -m "Update portfolio photos"
   git push -u origin HEAD
   ```

3. 在 [GitHub](https://github.com/sabrinali-linyi/photography-portfolio/pulls) 创建 Pull Request，确认 **base 为本仓库的 main**，compare 为自己的功能分支。这个仓库是 fork，注意不要选到上游仓库。
4. 等待 Netlify 检查完成，打开 PR 中的 Deploy Preview 验证改动。预览失败时先检查部署日志，修复后继续推送到同一分支。
5. 审核通过后合并到 `main`。Netlify 会自动部署。确认对应提交的状态为 **Published**，再打开官网复查。若需撤回，针对该 PR 创建 Revert PR 并合并。

---

基于 [JoaoFranco03/photography-portfolio](https://github.com/JoaoFranco03/photography-portfolio) 开发。许可见 [LICENSE](LICENSE)。AI 编码助手请参阅 [AGENTS.md](AGENTS.md)。
