**群书阁**（BookBlackNet，访问地址 [book.blacknet.cc.cd](https://book.blacknet.cc.cd/)）是一个长篇小说的写作与阅读空间，定位为“长篇 · 连载 · 私密书稿”。站点主张“把故事写成一本书”：章节化管理、专注写作、浏览器本地存稿，写完再发布，正文以密文存进书籍仓库。<sup id="cite_ref-1" class="reference"><a href="#cite_note-1">[1]</a></sup>

## 主要功能

| 栏目 | 说明 |
| --- | --- |
| 书库 | 展示最近更新的作品，可按分类筛选，并按最近更新、字数或书名排序 |
| 作品集 | 汇总展示站点内的作品 |
| 写作台 | 章节化的写作界面，草稿保存在浏览器本地 |
| 我的书架 | 收藏作品与继续阅读 |
| 格式转换 | 提供作品格式转换工具 |
| 搜索 | 按书名、作者或标签搜索书籍 |
| 赞助 | 支持站点运营 |

首页同时展示作品数、总字数与章节数等统计信息，以及“继续阅读”入口。

## 技术与数据

- 站点配置集中在 `assets/js/config.js`，书籍仓库为 GitHub 上的 `Chengxidaxia/BookBlackNet`，书目索引为 `docs/books/index.json`，书籍文件位于 `docs/books/`。<sup id="cite_ref-2" class="reference"><a href="#cite_note-2">[2]</a></sup>
- 书籍正文以 **AES-GCM** 密文存储。
- 数据读取顺序为：本站同源 → jsDelivr CDN → 仓库 API；CDN 版本戳按 3 分钟分桶，发布成功后会主动刷新版本戳以保证立即看到新内容。
- 使用 marked 与 DOMPurify 在浏览器本地渲染并净化 Markdown。
- 页脚提供服务状态入口（status.blacknet.cc.cd/bnet）。

## 参见

- [[群档案]]：同系列的群组内容收录站点
- [[GitHub]]：书籍数据仓库所在平台
- [[Markdown]]：正文书写格式

## 参考资料

<ol class="references">
<li id="cite_note-1"><a href="#cite_ref-1">↑</a> 群书阁. <a href="https://book.blacknet.cc.cd/" class="external">群书阁 · BookBlackNet</a>. [2026-12-20].</li>
<li id="cite_note-2"><a href="#cite_ref-2">↑</a> 群书阁. <a href="https://book.blacknet.cc.cd/assets/js/config.js" class="external">站点配置 config.js</a>. [2026-12-20].</li>
</ol>
