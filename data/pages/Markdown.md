**Markdown** 是一种轻量级标记语言，由约翰·格鲁伯（John Gruber）于 2004 年创建，旨在让人们使用纯文本格式书写结构化文档，同时保持源文件的可读性，并可方便地转换为 HTML。<sup id="cite_ref-1" class="reference"><a href="#cite_note-1">[1]</a></sup>

在 PrtCWiki 中，每一个条目都以 Markdown 文件的形式保存在 [[GitHub]] 仓库的 `data/pages/` 目录下。后端读取这些文件并返回给前端，由浏览器解析 Markdown，同时支持 MediaWiki 风格的 `[[内部链接]]` 语法。

## 历史

- **2004 年**：约翰·格鲁伯发布 Markdown 语法与 Perl 转换脚本，最初用于在博客中更方便地写作。
- **2010 年代**：GitHub、Reddit、Stack Overflow 等平台陆续采用 Markdown，使其成为开发者文档的事实标准。
- **2014 年**：CommonMark 规范启动，旨在消除不同实现之间的解析差异。<sup id="cite_ref-2" class="reference"><a href="#cite_note-2">[2]</a></sup>
- **2017 年**：GitHub 发布 GitHub Flavored Markdown（GFM）规范，加入表格、任务列表、自动链接等扩展。<sup id="cite_ref-3" class="reference"><a href="#cite_note-3">[3]</a></sup>

## 基础语法

| 效果 | 语法 |
| --- | --- |
| 标题 | `## 二级标题` |
| 粗体 | `**粗体文字**` |
| 斜体 | `*斜体文字*` |
| 链接 | `[链接文字](https://example.org)` |
| 图片 | `![替代文字](图片地址)` |
| 无序列表 | `- 列表项` |
| 有序列表 | `1. 列表项` |
| 引用 | `> 引用文字` |
| 行内代码 | `` `code` `` |
| 代码块 | 三个反引号包裹多行代码 |

## 扩展语法

PrtCWiki 使用的解析器还支持以下常用扩展：

1. **表格**：使用竖线与连字符绘制，如上方的基础语法表。
2. **围栏代码块**：使用三个反引号并标注语言名称。
3. **自动链接**：直接书写的网址会被转换为可点击的链接。
4. **删除线**：使用 `~~删除文字~~`。
5. **HTML 片段**：在受控的白名单范围内允许嵌入原始 HTML，用于参考资料等结构。

## 在本站中的应用

PrtCWiki 的内容管线可以概括为四个步骤：

1. 后端通过 GitHub API 读取 Markdown 源文件，并按短时缓存返回给前端；
2. 前端由 markdown-it 解析并渲染为 HTML，其中 `[[条目名称]]` 会被转换为站内链接或红色链接；
3. 使用 DOMPurify 对生成的 HTML 进行净化，再交由 React 渲染到页面中；
4. 保存编辑时，前端把 Markdown 原文发送给后端，由后端提交回 GitHub 仓库。

这种设计让条目文件保持纯文本、易于版本管理，同时由前端负责呈现 MediaWiki 风格的页面外观，例如信息框、目录、参考资料与分类栏。

## 参见

- [[Wiki语法]]：本站的完整编辑语法说明
- [[GitHub]]：Markdown 条目的存储与版本管理平台
- [[静态网站]]：Markdown 如何被构建为可浏览的站点
- [[帮助:编辑指南]]：开始编辑本站条目

## 参考资料

<ol class="references">
<li id="cite_note-1"><a href="#cite_ref-1">↑</a> John Gruber. <a href="https://daringfireball.net/projects/markdown/" class="external">Markdown</a>. [2026-12-19].</li>
<li id="cite_note-2"><a href="#cite_ref-2">↑</a> CommonMark. <a href="https://commonmark.org/" class="external">CommonMark Spec</a>. [2026-12-19].</li>
<li id="cite_note-3"><a href="#cite_ref-3">↑</a> GitHub. <a href="https://github.github.com/gfm/" class="external">GitHub Flavored Markdown Spec</a>. [2026-12-19].</li>
</ol>
