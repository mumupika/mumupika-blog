# mumupika 的博客

使用 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)（Jekyll）搭建的个人学习笔记博客。

- 正式站点（`master` 分支）：<https://mumupika.github.io/mumupika-blog/>
- 草稿预览（`dev` 分支）：<https://mumupika.github.io/mumupika-blog/dev/>
- 仓库：<https://github.com/mumupika/mumupika-blog>

两个地址都由同一个 GitHub Actions 工作流构建。`master` 只生成正式文章，`dev` 会把 `published: false`（以及未来日期）的文章一起生成到 `/dev/` 子目录。修改任一个分支并 push 都会重新部署两者。

## 第一次使用前：在 GitHub 网页上做一次设置

1. 打开仓库的 **Actions** 页。如果 GitHub 提示 fork 的工作流被禁用，点 **I understand my workflows, go ahead and enable them**。
2. 打开 **Settings → Pages → Build and deployment**，把 **Source** 设为 **GitHub Actions**（不是 “Deploy from a branch”）。
3. 回到 **Actions**，运行 **Build and Deploy**（或随便 push 一次），等绿色对勾。部署完成后首页和上面的 `/dev/` 预览地址应当可以访问。

以后就不需要再改这两个设置；日常只需要 commit + push。

## 最常用：从草稿到发布

所有写作建议都在 `dev` 分支完成。开始前先同步：

```bash
git switch dev
git pull
```

### 1. 新建文章

复制模板：

```bash
cp _templates/post.md _posts/2026-12-20-gpu-memory-notes.md
```

文件名规则：`YYYY-MM-DD-短英文slug.md`。日期决定默认的时间顺序，后面的 `slug` 会成为文章 URL（`/posts/<slug>/`）。然后修改 front matter：

```yaml
---
title: "GPU 显存笔记"
date: 2026-12-20 10:00:00 +0800
categories: [Essay-Reading, 2025]
math: true
published: false
media_subpath: /assets/img/posts/essay-reading-2025
---

正文写在这里。不用再写一个一级标题，Chirpy 会用 `title` 显示标题。
```

字段说明：

| 字段 | 作用 |
| --- | --- |
| `title` | 页面和文章列表显示的标题。 |
| `date` | 发布日期/时间；请带上 `+0800`。 |
| `categories` | 分类，写 1 个或 2 个（见下一节）。 |
| `math: true` | 为这篇文章加载 MathJax。没有公式可改为 `false`，也可以省略。 |
| `published: false` | 草稿：正式站不显示，`dev` 预览仍会显示。写完后改成 `true` 才会进入正式站。 |
| `media_subpath` | 可选。文章使用本地图片时，图片相对于 `assets/img/posts/` 的目录；没有本地图片可省略。 |

### 2. 推送并看草稿效果

```bash
git add _posts/2026-12-20-gpu-memory-notes.md assets/img/posts/
git commit -m "draft: GPU 显存笔记"
git push origin dev
```

等 **Actions → Build and Deploy** 变绿，打开：

<https://mumupika.github.io/mumupika-blog/dev/>

`dev` 的构建命令带 `--unpublished --future`，所以 `published: false` 的文章和未来日期的文章都会出现在这里。正式站不会出现它们。

### 3. 发布

在 `dev` 上把文章的 `published: false` 改成 `published: true`，提交并 push，然后把它合并到 `master`：

```bash
git add _posts/2026-12-20-gpu-memory-notes.md
git commit -m "publish: GPU 显存笔记"
git push origin dev

git switch master
git pull
git merge dev
git push origin master
```

也可以全程在 GitHub 网页上操作：在 `dev` 分支改文件并提交，然后打开 **Pull requests → New pull request**，设置 `base: master`、`compare: dev`，创建并合并 PR。

等 Action 完成后，正式站就能看到了；`dev` 分支和 `/dev/` 预览保持不变。

### 4. 不发布 / 暂时隐藏

在 `dev` 上把 `published: true` 改回 `published: false`，提交并合并到 `master`：

```bash
git add _posts/2026-12-20-gpu-memory-notes.md
git commit -m "hide: GPU 显存笔记"
git push origin dev
git switch master
git merge dev
git push origin master
```

文章不会从仓库删除，只是不会出现在正式站。它仍然可以在 `/dev/` 看到。以后把 `published` 改回 `true` 再合并即可重新发布。

> 提示：也可以在还没写完时把 `date` 设到未来；正式站不会显示未来文章，而 `dev` 预览会显示。最稳妥的做法仍然是使用 `published: false`。

## 分类怎么用

分类只由 front matter 的 `categories` 决定，**不需要改任何配置，也不依赖 `_posts` 里文件的目录**。写 1 个值是顶层分类，写 2 个值就是“顶层 / 子分类”：

```yaml
categories: [OS, Chcore-Lab-Notes]
```

保存并 push 后，Chirpy 会自动生成分类导航和分类页。新增分类只要在 `categories` 里写一个以前没用过的名字即可。约束有两个：

1. 最多两级。
2. 每个分类名在整个站点里要唯一（避免一层、二层同名导致分类页混在一起）。

原 `blog_copy` 文件夹到分类的对应关系已经整理好了：

| 原文件夹 | `categories` | `media_subpath` | 篇数 |
| --- | --- | --- | ---: |
| `DataBase/` | `[DataBase]` | `/assets/img/posts/database` | 8 |
| `Essay-Reading/` | `[Essay-Reading]` | `/assets/img/posts/essay-reading` | 1 |
| `Essay-Reading/2025/` | `[Essay-Reading, 2025]` | `/assets/img/posts/essay-reading-2025` | 16 |
| `Essay-Reading/AI4IC/` | `[Essay-Reading, AI4IC]` | `/assets/img/posts/essay-reading-ai4ic` | 1 |
| `Essay-Reading/Book_Reading/VLSI_Physical_Design/` | `[Essay-Reading, Book-Reading-VLSI-Physical-Design]` | `/assets/img/posts/essay-reading-book-reading-vlsi-physical-design` | 1 |
| `Notes/Computer_arch/` | `[Notes, Computer-Arch]` | `/assets/img/posts/notes-computer-arch` | 4 |
| `Notes/Digital_IC/` | `[Notes, Digital-IC]` | `/assets/img/posts/notes-digital-ic` | 3 |
| `OS/6.1810/Notes/` | `[OS, 6.1810-Notes]` | `/assets/img/posts/os-6-1810-notes` | 2 |
| `OS/6.1810/labs/` | `[OS, 6.1810-labs]` | `/assets/img/posts/os-6-1810-labs` | 2 |
| `OS/Chcore-Lab/Notes/` | `[OS, Chcore-Lab-Notes]` | `/assets/img/posts/os-chcore-lab-notes` | 13 |
| `OS/Chcore-Lab/labs/` | `[OS, Chcore-Lab-labs]` | `/assets/img/posts/os-chcore-lab-labs` | 6 |
| `OS/misc/` | `[OS, OS-Misc]` | `/assets/img/posts/os-misc` | 1 |
| `SystemVerilog/` | `[SystemVerilog]` | `/assets/img/posts/systemverilog` | 1 |
| `misc/` | `[misc]` | `/assets/img/posts/misc` | 14 |

原文件夹中的下划线、三级目录等已按上表转换成 Chirpy 支持的两级分类；例如 `OS/misc` 的二级分类叫 `OS-Misc`，以免和顶层 `misc` 重名。原来的 73 篇文章都已在各自 front matter 中设置好，不需要手工补。

## 图片怎么放

现有的 808 个图片文件都放在 `assets/img/posts/<组名>/` 下，文章里只写文件名：

```markdown
![图片说明](upload_xxx.png)
```

文章 front matter 的 `media_subpath` 会把图片路径自动补成 `/mumupika-blog/assets/img/posts/<组名>/upload_xxx.png`，因此：

- 给现有文章加图：把图片放进对应组的目录，引用文件名即可（具体目录见上表的 `media_subpath`）。
- 新建一组文章：建一个 `assets/img/posts/新组名/`，并在新文章里写 `media_subpath: /assets/img/posts/新组名`。
- 不要写回旧的 `./assets/xxx.png` 相对路径；移动 `_posts` 后它不会指向正确的位置。
- 如果原文使用远程图片地址，Markdown 仍可照常写 `https://...`。主题不会改写远程地址。

整个 `assets/lib/` 已经随仓库自带（MathJax、字体、图标等），所以无需额外安装静态资源，也没有外部 CDN 依赖。

## MathJax 与 Markdown

73 篇现有文章都已有 `math: true`。写公式时：

- 行内公式：`$E = mc^2$`
- 块级公式：前后留空行，单独成行，例如 `$$ ... $$`。
- 不要把以前那种 `<script>MathJax...</script>` 再粘进文章；主题会根据 `math: true` 自动加载 HTTP 本地 MathJax。原来的手工脚本已移除。
- 代码块用三反引号并写语言；表格、脚注、图片等按普通 Markdown 写。右侧目录由主题自动生成（`_config.yml` 中 `toc: true`），原来的 `[TOC]` 标记已移除。

例如：

````markdown
行内：$O(n \log n)$

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
````

## 本地预览（可选）

本机需要 Ruby 3.4。仓库目录内执行：

```bash
bundle install
bundle exec jekyll serve --livereload --unpublished --future
```

然后打开终端输出的地址：<http://127.0.0.1:4000/mumupika-blog/>。

- 加 `--unpublished --future` 与 `dev` 的线上预览一致，会显示草稿。
- 如果只想模拟 `master` 的正式站，去掉这两个参数即可。
- 不想用本地 Ruby，也可以直接 push 到 `dev` 看线上预览。

## 常见问题

- **push 后 Actions 失败，提示 Pages 未启用或 Not Found**：确认 Settings → Pages → Source 已选 **GitHub Actions**。
- **文章没有出现在正式站**：检查 `published` 是否为 `true`，`date` 是否已到，以及是否已把 `dev` 合并进 `master`。
- **想改分类名**：批量替换相应 front matter 中的名字即可；分类页会自动更新。
- **想改站点标题/副标题/链接**：编辑 `_config.yml` 的 `title`、`tagline`、`description`、`url`、`baseurl`。
- **已知问题**：`_posts/2024-12-04-os-chcore-lab-labs-lab3.md` 中还有 2 处 cnblogs 图片链接返回 HTTP 403，已按当时的要求保留为远程链接。其他人可以正常访问之后，把图片存到 `assets/img/posts/os-chcore-lab-labs/`，并把对应 `https://...` 改成文件名即可。

## 本次导入做了什么

- 73 篇原 Markdown 转成 `_posts/YYYY-MM-DD-英文slug.md`，每个文章的第一个一级标题移入 `title`。
- 日期使用原文件的最后修改时间（Asia/Shanghai）；想调整顺序直接改 front matter 的 `date` 和文件名前缀。
- 从 H1 以外整理出 14 个文件夹分类；全部设置 `math: true`、`published: true`。
- 820 处本地图片引用改由 `media_subpath` + 文件名定位，图片复制到 `assets/img/posts/`。
- 删除 14 个旧 MathJax `<script>` 块和 14 个 `[TOC]` 行；转换 6 个 `=300x` 图片尺寸写法；移除 1 篇 Pandoc 的旧 YAML 头。
- 成功保留原文的 2 处远程图片引用（见上面的已知问题）。
