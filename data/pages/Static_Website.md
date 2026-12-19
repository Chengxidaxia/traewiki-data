**静态网站**（Static Website）是指由预先构建好的静态文件——HTML、CSS、JavaScript、图片与字体等——组成，服务器在收到请求时直接返回这些文件，而无需在每次请求时动态生成页面内容的网站类型。<sup id="cite_ref-1" class="reference"><a href="#cite_note-1">[1]</a></sup>

与需要服务器端渲染或数据库查询的动态网站相比，静态网站结构简单、加载迅速、攻击面小，并且可以直接部署到 CDN 或静态托管平台。<sup id="cite_ref-2" class="reference"><a href="#cite_note-2">[2]</a></sup> PrtCWiki 采用了静态前端与 Node.js 后端结合的架构：页面框架与脚本在构建阶段由 Vite 生成，条目内容与写入操作则经由后端通过 [[GitHub]] API 完成。

## 主要特点

| 维度 | 静态网站 | 传统动态网站 |
| --- | --- | --- |
| 页面生成 | 构建时预先生成 | 每次请求时由服务端生成 |
| 运行依赖 | 几乎只需要静态文件服务器 | 需要应用服务器与数据库 |
| 访问速度 | 易于通过 CDN 就近分发 | 受源站计算与数据库影响 |
| 安全面 | 较小，无服务端执行逻辑 | 需要防护注入、会话等风险 |
| 内容更新 | 重新构建或由外部数据驱动 | 直接在后台修改 |
| 典型部署 | 对象存储、CDN、静态托管 | 云服务器、容器、PaaS |

## 构建与部署流程

常见的静态网站工作流包括以下步骤：

1. **编写内容与模板**：使用 Markdown、MDX 或其他内容格式编写页面。
2. **生产构建**：通过 Vite、Hugo、Eleventy 等工具生成 HTML、CSS 与 JavaScript 产物。
3. **上传静态资源**：将构建产物发布到静态托管服务或 CDN。
4. **缓存与失效**：为带哈希的静态资源设置长期缓存，为入口页面设置较短缓存。

## 与数据仓库结合

纯静态网站在内容更新时通常需要重新构建。为了让编辑即时生效，PrtCWiki 采用了“静态前端 + Node.js 后端 + 外部数据仓库”的思路：

- **前端静态产物**：界面、样式与脚本由 [[Trae]] 构建并托管，更新频率低。
- **同源 Node.js 后端**：本站的后端是一个 Node.js 20 服务，既托管前端构建产物，也提供 `/api/*` 接口。
- **内容动态读取**：站点启动时，前端请求 `/api/wiki/bootstrap`，由后端从 GitHub 读取 `site.json` 与 `pages.json`；打开条目时再按需读取对应的 Markdown 文件。
- **后端代写**：编辑保存时，前端把内容发送给后端，后端验证 GitHub OAuth 会话后，通过 GitHub REST API 写入仓库，浏览器无需持有任何 GitHub 令牌。
- **版本历史即内容历史**：每次保存对应一次 Git 提交，修订历史与旧版本阅读直接来自仓库提交记录。

这种架构兼顾了静态部署的简单快速与动态站点的编辑体验：重要逻辑集中在后端，访问令牌与会话都在服务端管理，内容维护不依赖重新发布前端。

## 优点与局限

**优点：**

- 前端资源构建产物不可变，便于缓存、回滚与审计；
- 后端无需数据库，状态只保存在 GitHub 仓库与签名 Cookie 中；
- 内容与展示分离，数据可以存放在任何支持 Git 的仓库中。

**局限：**

- 需要运行一个 Node.js 服务进程（本站由 Trae 的函数计算托管）；
- 写入能力依赖外部服务与后端令牌，需要谨慎管理权限；
- 后端对条目正文有短时缓存，直接修改仓库后可能需要几十秒才会生效。

## 参见

- [[Trae]]：本站的构建与托管环境
- [[GitHub]]：内容数据的存储与版本控制
- [[MediaWiki]]：传统动态维基软件的代表
- [[帮助:编辑指南]]：在本站参与编辑的方法

## 参考资料

<ol class="references">
<li id="cite_note-1"><a href="#cite_ref-1">↑</a> MDN Web Docs. <a href="https://developer.mozilla.org/zh-CN/docs/Glossary/Static_site" class="external">静态网站 — MDN</a>. [2026-12-19].</li>
<li id="cite_note-2"><a href="#cite_ref-2">↑</a> Cloudflare. <a href="https://www.cloudflare.com/learning/performance/static-site-generator/" class="external">What is a static site generator?</a>. [2026-12-19].</li>
</ol>
