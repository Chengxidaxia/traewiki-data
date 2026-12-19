**GitHub** 是一个使用 Git 进行版本控制的软件源代码托管与协作平台，由汤姆·普雷斯顿-维尔纳（Tom Preston-Werner）、克里斯·万斯特拉斯（Chris Wanstrath）等人于 2008 年创立，2018 年被微软收购。<sup id="cite_ref-1" class="reference"><a href="#cite_note-1">[1]</a></sup> 开发者可以在 GitHub 上托管代码仓库、提交修改、审查拉取请求、管理议题，并通过 Actions 运行自动化流程。

TraeWiki 的全部内容数据都保存在 GitHub 仓库 `Chengxidaxia/traewiki-data` 中：页面索引 `data/pages.json` 与各个 Markdown 条目文件共同构成维基站点的数据层，前端的每一次编辑也会以提交的形式写入该仓库。<sup id="cite_ref-2" class="reference"><a href="#cite_note-2">[2]</a></sup>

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

这种结构使得任何一次修订都可以被精确还原。TraeWiki 的“查看历史”功能正是通过读取条目文件的提交记录实现的，而旧版本页面对应的是某个历史提交中的文件内容。

## 作为知识库的数据后端

在 TraeWiki 中，GitHub 扮演“内容数据库”的角色，流程如下：

1. **读取索引**：页面加载时从 `raw.githubusercontent.com` 获取 `data/site.json` 与 `data/pages.json`。
2. **按需读取条目**：打开条目时再获取对应的 `data/pages/<slug>.md` 文件。
3. **在站内编辑**：用户在浏览器中提供 GitHub 访问令牌后，前端通过 REST API 验证身份。
4. **原子提交**：保存时调用 Git Data API，在一次提交中同时更新条目文件与 `pages.json`。
5. **历史与对比**：通过提交记录接口列出修订历史，并可读取任意历史提交中的旧版本内容。

## 访问令牌与安全

为了让静态站点能够代表用户写入仓库，TraeWiki 使用**细粒度个人访问令牌**（Fine-grained personal access token）：

- 建议仅授权 `traewiki-data` 这一个仓库；
- 权限只需要 **Contents: Read and write**；
- 令牌只保存在当前浏览器的本地存储中，并直接发送到 `api.github.com`；
- 不要在不信任的设备上保存令牌，使用完毕后可在 GitHub 设置中撤销。

## 参见

- [[Markdown]]：本站条目的书写格式
- [[Wiki语法]]：本站的编辑语法说明
- [[静态网站]]：GitHub 仓库如何为静态前端提供数据
- [[Trae]]：本站的托管与构建环境
- [[帮助:编辑指南]]：登录与保存的详细步骤

## 参考资料

<ol class="references">
<li id="cite_note-1"><a href="#cite_ref-1">↑</a> GitHub. <a href="https://github.com/about" class="external">About GitHub</a>. [2026-12-19].</li>
<li id="cite_note-2"><a href="#cite_ref-2">↑</a> GitHub Docs. <a href="https://docs.github.com/rest" class="external">GitHub REST API</a>. [2026-12-19].</li>
</ol>
