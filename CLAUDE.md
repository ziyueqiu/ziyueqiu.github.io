# 个人主页维护说明

线上地址 https://ziyueqiu.github.io 。al-folio（Jekyll）模板，源码在 `main`，构建结果在 `gh-pages`。

## 命令

| 做什么 | 命令 |
|---|---|
| 本地预览 | `bin/site preview`，打开 http://127.0.0.1:4000 |
| 试跑发布（不推送） | `bin/site publish --dry-run` |
| 发布 | 先 commit，再 `bin/site publish` |

不要用模板自带的 `bin/deploy`：它会清空工作目录（包括 `vendor/`）并强推。

换电脑：`brew install ruby@3.2 imagemagick`，然后 `PATH=/opt/homebrew/opt/ruby@3.2/bin:$PATH bundle install`。

## 改内容

| 改什么 | 文件 |
|---|---|
| 首页简介 | `_pages/about.md` |
| 新闻 | `_news/announcement_N.md`，复制最近一篇，改 `date` 和正文 |
| 论文 | `_bibliography/papers.bib` |
| 简历 | 覆盖 `assets/pdf/CV_Ziyue_Qiu.pdf`，文件名不变 |

## 加一篇论文

1. 在 `papers.bib` 加条目。新年份还要加进 `_pages/publications.md` 的 `years`，否则不显示。
2. PDF 和 slides 都放 `assets/pdf/`，命名 `<名字>-paper.pdf`、`<名字>-slides.pdf`；bib 里只写文件名：`pdf = {Moirai-paper.pdf}`。不要链接到 PDL、cs.cmu.edu 等外部 PDF；USENIX 例外，它免费开放，直接用官方链接。
3. 可选：`preview = {X-fig.png}`（图放 `assets/img/publication_preview/`）、`award`、`code`、`html`。没有 preview 时用 `abbr` 显示标签。

## 待补

- QMDB（PVLDB Vol. 20）：正式发表后补 `number`、`pages`、`doi`、`url`、`abstract`、`pdf`、`preview`。arXiv 2501.05262 是标题和作者都不同的早期版本，不要当作本文 PDF。
