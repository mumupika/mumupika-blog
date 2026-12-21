# Chirpy 双分支博客模板使用手册

这是一个基于 [Jekyll](https://jekyllrb.com/) 和 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 的 GitHub Pages 博客模板。它用两个分支管理内容：

- **`master`**：正式发布的站点。
- **`dev`**：写作分支。这里可以看到未发布草稿的线上预览。

两个分支共用一套 GitHub Actions 工作流。每次 push 会同时构建正式站和 dev 预览，再一起部署到 GitHub Pages。

## 目录结构

```text
.
├── _posts/<分类>/<子分类>/ 文章；目录名与 categories 对应，文件名必须是 YYYY-MM-DD-slug.md
├── _tabs/                  顶部导航页（关于、分类、归档等）
├── _templates/post.md      新文章模板
├── _plugins/               文章最后修改时间等站点插件
├── _data/                  联系方式、分享按钮等数据
├── assets/img/posts/       文章图片（按组存放在子目录中）
├── assets/lib/             自托管 MathJax、字体、图标等静态库
├── _config.yml             站点设置
├── Gemfile                 本地构建的依赖
└── .github/workflows/pages-deploy.yml
```

生成目录 `_site/`、`vendor/`、`.bundle/`、`.jekyll-cache/` 和 `Gemfile.lock` 是本地构建产物，已被 `.gitignore` 忽略，不需要提交。

## 1. 一次性的 GitHub 设置

### 1.1 启用 Actions

打开仓库的 **Actions** 页面。如果看到 fork 仓库的工作流被禁用的提示，点击 **I understand my workflows, go ahead and enable them**。

### 1.2 启用 Pages

打开 **Settings → Pages → Build and deployment**，把 **Source** 设为 **GitHub Actions**。

### 1.3 设置部署环境

工作流的 deploy job 使用名为 **`blog env`** 的 GitHub Actions 环境。请在 **Settings → Environments** 中创建它（如果尚不存在），并把 **Deployment branches and tags** 设为 **No restriction**；或者只添加 `master` 和 `dev` 两条分支规则。

不要只允许 `master`，否则由 `dev` 推送触发的运行会在 deploy 阶段被环境的分支保护规则拦截。

### 1.4 站点地址

在 `_config.yml` 中设置：

```yaml
url: "https://<你的 GitHub 用户名>.github.io"
baseurl: "/<仓库名>"
github:
  username: <你的 GitHub 用户名>
```

- 如果仓库名是 `<用户名>.github.io`，`baseurl` 留空。
- 如果仓库名是 `my-blog`，`url` 仍是 `https://<用户名>.github.io`，`baseurl` 是 `/my-blog`。
- 同一文件里还可以修改 `title`、`tagline`、`description`、`lang`、`timezone`、社交链接等站点信息。
- 不要把 `_config.yml` 的 `cdn` 填成外部图片 CDN；文章图片是仓库内自托管的。

设置完成后，等 **Actions → Build and Deploy** 变绿。正式站地址为 `https://<用户名>.github.io/<仓库名>/`，dev 预览地址为 `https://<用户名>.github.io/<仓库名>/dev/`。

## 2. 日常写作流程

所有写作都在 `dev` 分支完成。先同步：

```bash
git switch dev
git pull
```

### 2.1 新建草稿

```bash
mkdir -p _posts/OS/Chcore-Lab-Notes
cp _templates/post.md _posts/OS/Chcore-Lab-Notes/2026-01-15-my-new-post.md
```

文件名必须是 `YYYY-MM-DD-短英文slug.md`。日期前缀影响默认时间顺序；`slug` 会成为文章 URL（`/posts/<slug>/`）。这篇文章的 `categories` 写 `[OS, Chcore-Lab-Notes]`，所以文件放在 `_posts/OS/Chcore-Lab-Notes/`。然后编辑文件头部的 front matter：

```yaml
---
title: "文章标题"
date: 2026-01-15 10:00:00 +0800
categories: [分类, 子分类]
math: true
published: false
---

正文从这里开始。
```

- `title`：文章标题。**不要在正文里再写一级标题**，Chirpy 会把 `title` 渲染成文章标题。
- `date`：带时区 `+0800` 的日期时间，用于排序和显示。
- `categories`：一或两个分类，见下面“分类”。
- `math: true`：为这篇文章加载 MathJax。没有公式时可改成 `false` 或删掉这一行。
- `published: false`：草稿。正式站不显示，但 dev 预览会显示。
- 还可以使用 `description: "..."` 自定义摘要、`toc: false` 关闭右侧目录、`tags: [tag1, tag2]` 添加标签。

### 2.2 推送到 dev 看预览

```bash
git add _posts/OS/Chcore-Lab-Notes/2026-01-15-my-new-post.md assets/img/posts/
git commit -m "draft: 文章标题"
git push origin dev
```

打开 **Actions → Build and Deploy** 等它变绿，然后访问：

```text
https://<用户名>.github.io/<仓库名>/dev/
```

dev 的构建带 `--unpublished --future`，所以 `published: false` 的文章以及日期在未来的文章都会出现在预览里。正式站不会显示它们。

### 2.3 正式发布

确认预览无误后，在 `dev` 上把 `published: false` 改为 `published: true`，提交并 push，再合并到 `master`：

```bash
git add _posts/OS/Chcore-Lab-Notes/2026-01-15-my-new-post.md
git commit -m "publish: 文章标题"
git push origin dev

git switch master
git pull
git merge dev
git push origin master
```

也可以在 GitHub 网页上操作：在 `dev` 分支提交后，进入 **Pull requests → New pull request**，选择 `base: master`、`compare: dev`，创建并合并 PR。

等 Action 完成后，正式站就会出现文章。`dev` 分支和 `/dev/` 预览保持不变。

### 2.4 不发布或暂时隐藏文章

在 `dev` 上把 `published: true` 改回 `published: false`，提交后合并到 `master`：

```bash
git add _posts/OS/Chcore-Lab-Notes/2026-01-15-my-new-post.md
git commit -m "hide: 文章标题"
git push origin dev

git switch master
git merge dev
git push origin master
```

文章不会从仓库删除，只是从正式站隐藏；它仍然可以在 `/dev/` 预览中看到。以后把 `published` 改回 `true` 再合并即可重新发布。

> 另一种延后发布的方法：使用未来的 `date`。正式站不会生成未来日期的文章，而 dev 预览会生成。最可靠的草稿开关仍是 `published: false`。

## 3. 分类

分类由 front matter 的 `categories` 决定。**`_posts` 内的子文件夹不会自动成为分类**，它们只是方便在本地按主题浏览。Jekyll 会从目录推导分类的情况是 `_posts` 的上层目录（例如 `OS/_posts/...`），不是 `_posts/OS/...`。

切换分类时，必须修改文章的 `categories`；为了本地文件树整齐，建议同时移动到对应目录。本仓库目前让**目录路径和 `categories` 对齐**，例如：

- `_posts/OS/Chcore-Lab-Notes/xxx.md` → `categories: [OS, Chcore-Lab-Notes]`
- `_posts/DataBase/xxx.md` → `categories: [DataBase]`

```yaml
categories: [OS, Chcore-Lab-Notes]   # 一级分类 / 二级分类
categories: [Database]              # 只有一级分类
```

- 写 1 个值是一级分类，写 2 个值是“一级分类 / 子分类”；Chirpy 最多支持两级。
- 保存并 push 后会自动生成分类页和导航，不需要手工创建页面。
- 只移动文件到另一个文件夹、不修改 `categories` 时，文章仍属于原来的分类。
- 新增分类只需使用一个没用过的名字；也可以新建同名文件夹让本地结构更整齐，但分类页不会因为建了文件夹而自动出现。
- 每个分类名在全站必须唯一；不要让同一个名字既做一级分类又做二级分类，否则 `site.categories` 中的文章会混在一起。
- 移动文章不会改变文章 URL（仍为 `/posts/<slug>/`），仓库里使用 `/assets/...` 的图片路径也不用改。

### 3.1 自定义分类页的文章顺序

分类页默认按 `date` 倒序排列（最新的在前）。如果想在某一个分类或二级分类下按自己的阅读顺序排列，给文章加 `order`（数字，越小越靠前）：

```yaml
---
title: "Lab 0"
categories: [OS, Chcore-Lab-labs]
order: 1
---
```

- 例如要让 `Chcore-Lab-labs` 按 lab0 → lab5 排列，就分别写 `order: 1` 到 `order: 6`。
- 同一个顺序也用于文章底部的“上一篇 / 下一篇”：导航范围和当前文章的**最末级分类**（`categories` 数组的最后一项）一致；没有分类时退回全站日期顺序。
- 只影响分类页和同分类文章导航；首页仍按日期倒序，并可用 `pin: true` 单独置顶。
- 有 `order` 的文章按数字升序排在前面，未设置 `order` 的文章仍按日期倒序排在后面。
- `order` 写 YAML 数字，不要加引号；同一分类里不要用重复值。
- 该功能由仓库内的 `_layouts/category.html` 和 `_includes/post-nav.html` 覆盖模板实现，不需要改主题 gem。

## 4. 图片

图片路径使用**以仓库根目录为基准的绝对路径**（以 `/` 开头）。这种写法同时兼容 VS Code 内置 Markdown 预览和 Chirpy：

1. 把图片放入 `assets/img/posts/<组名>/`（或 `assets/img/` 下的其他位置）；
2. 在 Markdown 里写从仓库根开始的路径：

```markdown
![图片说明](/assets/img/posts/<组名>/diagram.png)
```

为什么两边都能用：

- **VS Code**：内置 Markdown 预览会把以 `/` 开头的路径相对于当前打开的 workspace 根目录解析。因此要用 VS Code 的「打开文件夹」打开仓库根目录，而不是只打开 `_posts` 或单独的文件。
- **网站**：Jekyll 构建时，主题会自动给这个路径加上 `site.baseurl`，线上地址变成 `/<仓库名>/assets/img/posts/<组名>/diagram.png`。

注意：

- 不要使用 `media_subpath` front matter；也不要写 `diagram.png`、`./assets/xxx.png` 这类相对路径。它们在 VS Code 中会相对 `_posts/<文章>.md` 解析，找不到 `assets`；线上也无法正确转换。
- 不要写 `/<仓库名>/assets/...`，仓库名由主题自动补上。
- 远程图片地址可以直接写 `https://...`，主题不会改写它。

## 5. MathJax 与 Markdown

在需要公式的文章 front matter 中写 `math: true`，Chirpy 就会加载自托管的 MathJax（无需联网加载脚本）。

- 行内公式：`$E = mc^2$`
- 块级公式：和正文之间留一个空行，独占一段：

```markdown
$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$
```

- 不要手工插入 `<script>MathJax...</script>`；它会与主题的 MathJax 加载逻辑冲突。
- 代码块用三反引号并注明语言；表格、脚注、列表、引用和图片都使用标准 Markdown。
- 右侧目录由主题自动生成（`_config.yml` 默认 `toc: true`）；不需要在正文里写 `[TOC]`。

## 6. 本地预览

### 6.1 VS Code 内置 Markdown 预览

用 **文件 → 打开文件夹** 打开仓库根目录（不是只打开 `_posts` 或单个 `.md` 文件）。打开任意文章后按 `Cmd+Shift+V`（Windows/Linux 为 `Ctrl+Shift+V`）即可打开内置 Markdown 预览。图片按上一节的 `/assets/...` 路径书写，就会正常显示。

内置预览只渲染 Markdown，不执行 Jekyll/Liquid：它不会套用 Chirpy 主题，不会生成分类页、归档页和文章列表，也不会因为 front matter 写了 `math: true` 就加载 MathJax。适合检查正文和图片；完整效果请用下一节。

参考：[VS Code 官方 Markdown 文档](https://code.visualstudio.com/docs/languages/markdown)。

### 6.2 Jekyll 本地服务（完整站点效果）

需要 Ruby 3.4 和 Bundler（macOS 可 `brew install ruby@3.4` 并把它的 `bin` 目录加入 `PATH`）。在仓库根目录执行：

```bash
bundle install
bundle exec jekyll serve --livereload --unpublished --future
```

然后打开终端显示的地址（它包含 `baseurl`）：

```text
http://127.0.0.1:4000/<仓库名>/
```

- `--unpublished --future` 与 dev 的线上预览一致，会显示草稿和未来日期的文章。
- 只模拟正式站时，去掉这两个参数。
- 构建静态文件：`bundle exec jekyll build`，输出在 `_site/`。
- 不想在本地装 Ruby，也可以直接 push 到 `dev` 看线上预览。

## 7. 部署机制与约束

工作流文件是 `.github/workflows/pages-deploy.yml`，`master` 或 `dev` 任一分支 push 都会触发：

1. 检出 `master`，构建正式站；
2. 再检出 `dev` 到 `dev-site/`，用 `--unpublished --future` 构建预览到 `/dev/` 子目录；
3. 把正式站和预览站作为一个 Pages artifact 一起部署。

需要注意：

- 不要调换“检出 dev”和“构建正式站”的顺序。否则 `dev-site/_posts` 会被当成正式站的 `_posts`，导致文章、分类和 sitemap 全部重复。
- 不要随意重命名 `master` 或 `dev`；若修改，请同步更新工作流中的 `branches` 和 `checkout` 的 `ref`。
- 工作流使用 `concurrency: pages`；连续 push 时旧运行可能被取消，以最新的一次为准。
- 工作流使用名为 `blog env` 的部署环境；若要改名，请同时修改 `settings → Environments`。

## 8. 常见问题

- **Pages 设置成功但 deploy 失败**：检查 `Settings → Environments → blog env` 的 Deployment branches and tags 是否允许触发的分支（推荐 No restriction，或允许 `master`、`dev`）。
- **正式站没有新文章**：确认 `published` 为 `true`、`date` 已经到、且 `dev` 已合并进 `master`。
- **push 后没有触发 Action**：检查是否推到了其他分支，以及 Actions 是否被禁用。
- **分类页面不对**：检查 `categories` 是否超过两级、名字是否在全站重复。
- **VS Code 中图片不显示**：确认是用「打开文件夹」打开仓库根目录，并且路径是 `/assets/...`（不是 `./assets/...`、文件名或带仓库名的路径）。
- **VS Code 中公式显示为原文**：内置 Markdown 预览不会根据 `math: true` 加载 MathJax；完整效果请用 Jekyll 本地服务，或给 VS Code 安装支持数学公式的 Markdown 扩展。
- **线上公式显示为原文**：确认该文章有 `math: true`，然后强制刷新页面以清除旧缓存。
- **想改站点名称、简介或社交链接**：修改 `_config.yml` 的 `title`、`tagline`、`description`、`social`、`github.username`。
- **想改导航页简介**：修改 `_tabs/about.md`；其他导航页在 `_tabs/` 中。

## 9. 常用 Git 操作

```bash
# 开始写文章前同步 dev
git switch dev
git pull

# 查看未提交的改动
git status

# 一次只提交指定文章
git add _posts/<分类>/<子分类>/<文件>.md
git commit -m "draft: ..."
git push origin dev

# 发布：把 dev 合并到 master
git switch master
git pull
git merge dev
git push origin master
git switch dev
```

本项目基于 Chirpy Starter，使用 MIT License。主题功能与更多选项请参考 [Chirpy 官方文档](https://github.com/cotes2020/jekyll-theme-chirpy/wiki)。
