**GitHub** 是一个使用 Git 进行版本控制的软件源代码托管与协作平台，由汤姆·普雷斯顿-维尔纳（Tom Preston-Werner）、克里斯·万斯特拉斯（Chris Wanstrath）等人于 2008 年创立，2018 年被微软收购。<sup id="cite_ref-1" class="reference"><a href="#cite_note-1">[1]</a></sup> 开发者可以在 GitHub 上托管代码仓库、提交修改、审查拉取请求、管理议题，并通过 Actions 运行自动化流程。

PrtCWiki 的全部内容数据都保存在 GitHub 仓库 `Chengxidaxia/traewiki-data` 中：页面索引 `data/pages.json` 与各个 Markdown 条目文件共同构成维基站点的数据层，站内的每一次编辑都会由后端以提交的形式写入该仓库。<sup id="cite_ref-2" class="reference"><a href="#cite_note-2">[2]</a></sup>

## 历史

- **2008 年**：GitHub 正式上线，主打“社交化编程”，为 Git 仓库提供网页界面与协作功能。
- **2010 年代**：Pull Request 成为开源协作的事实标准，GitHub 逐渐聚集了海量开源项目。
- **2018 年**：微软宣布收购 GitHub；交易于 2018 年 10 月完成。
- **2020 年代**：推出 Actions、Codespaces、Copilot 与更细粒度的权限令牌，平台能力从代码托管扩展到完整的软件协作流程。

## 核心功能

| 功能 | 说明 |
| --- | --- |
| 仓库（Repositories） | 存放代码、文档与数据，支持公开或私有 |
| 拉取请求（Pull Requests） | 在合并修改前进行讨论、审查与测试 |
| 议题（Issues） | 跟踪缺陷、需求与讨论 |
| Actions | 通过工作流自动执行构建、测试与部署 |
| Pages | 将仓库内容发布为静态网站 |
| API | 通过 REST 或 GraphQL 读写仓库数据 |
| 访问令牌 | 为脚本与第三方应用提供受控权限 |

## Git 数据模型

Git 将项目历史组织为一棵由若干对象组成的有向无环图：

- **blob**：文件内容本身。
- **tree**：目录结构，记录文件名与对应的 blob 或子树。
- **commit**：一次提交，包含根 tree、父提交、作者与提交说明。
- **ref**：分支或标签，指向某个提交对象。

这种结构使得任何一次修订都可以被精确还原。PrtCWiki 的“查看历史”功能正是通过读取条目文件的提交记录实现的，而旧版本页面对应的是某个历史提交中的文件内容。

## 作为知识库的数据后端

在 PrtCWiki 中，GitHub 扮演“内容数据库”的角色，所有访问都由后端通过 REST API 完成，流程如下：

1. **后端读取索引**：前端请求本站的 `/api/wiki/bootstrap` 时，后端通过 GitHub Contents API 读取 `data/site.json` 与 `data/pages.json` 并做短时缓存。
2. **按需读取条目**：打开条目时，前端请求 `/api/pages/<slug>`，后端再读取对应的 `data/pages/<slug>.md` 并返回给前端渲染。
3. **GitHub OAuth 登录**：用户通过 GitHub OAuth 授权登录，后端用授权码换取访问令牌并读取用户公开资料，随后丢弃该令牌，只签发本站的签名会话 Cookie。
4. **后端代写与原子提交**：保存编辑时，前端把修改发送给需要登录会话的后端接口；后端校验后调用 Git Data API，在一次提交中同时更新条目文件与 `pages.json`，提交作者署名为登录的 GitHub 用户。
5. **历史与对比**：后端通过提交记录接口列出修订历史，并可读取任意历史提交中的旧版本内容。
6. **搜索**：后端在内存缓存中读取条目正文并完成匹配与排序，前端只负责展示结果。

## 访问令牌与安全

PrtCWiki 的写入完全由后端代理，浏览器不接触任何 GitHub 令牌：

- 后端使用部署环境变量中的 GitHub 令牌访问 `traewiki-data` 仓库（需要 Contents 读写权限）；
- GitHub OAuth 登录返回的访问令牌仅用于读取用户公开资料，不持久化、不返回前端；
- 浏览器只持有一个 HttpOnly、SameSite=Lax 的签名会话 Cookie，用于向后端证明登录身份；
- 只有白名单内的 GitHub 账号才能完成登录并保存修改。

## 参见

- [[Markdown]]：本站条目的书写格式
- [[Wiki语法]]：本站的编辑语法说明
- [[静态网站]]：本站的前后端架构
- [[Trae]]：本站的托管与构建环境
- [[帮助:编辑指南]]：GitHub 登录与保存的详细步骤

## 参考资料

<ol class="references">
<li id="cite_note-1"><a href="#cite_ref-1">↑</a> GitHub. <a href="https://github.com/about" class="external">About GitHub</a>. [2026-12-19].</li>
<li id="cite_note-2"><a href="#cite_ref-2">↑</a> GitHub Docs. <a href="https://docs.github.com/rest" class="external">GitHub REST API</a>. [2026-12-19].</li>
</ol>
