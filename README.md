# TraeWiki 数据仓库

本仓库是 **TraeWiki** 的内容数据源。前端站点由 Trae 托管，运行时会从本仓库读取页面索引与 Markdown 条目；在站点内登录 GitHub 令牌后提交的编辑，也会通过 GitHub API 直接写入这里。

## 目录结构

```text
data/
├── site.json          # 站点名称、简介、特色条目与“你知道吗”
├── pages.json         # 页面索引：标题、slug、摘要、分类、信息框与更新时间
└── pages/
    ├── Wikipedia.md   # 条目正文（Markdown，支持 [[内部链接]]）
    ├── MediaWiki.md
    └── ...
```

## 编辑方式

- **在站点内编辑**：打开 TraeWiki，点击“编辑”，使用具有本仓库 Contents 读写权限的 GitHub 令牌登录后保存。每次保存都会以一次提交写入条目文件与 `pages.json`。
- **直接修改仓库**：编辑 `data/pages/*.md` 或 `data/pages.json` 并提交到 `main` 分支，站点刷新后即可看到变化。

## 添加新条目

1. 在 `data/pages/` 下新建 `<slug>.md`，正文使用 Markdown。
2. 在 `data/pages.json` 的 `pages` 数组中追加一条记录：

```json
{
  "title": "条目名称",
  "slug": "Entry_Slug",
  "file": "Entry_Slug.md",
  "summary": "一句话摘要",
  "categories": ["分类一"],
  "createdAt": "2026-12-19T12:00:00+08:00",
  "updatedAt": "2026-12-19T12:00:00+08:00"
}
```

3. 提交并推送到 `main` 分支。

## 协议

除非另有说明，本仓库中的文字内容在 [知识共享 署名-相同方式共享 4.0 协议](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans) 条款下提供。
