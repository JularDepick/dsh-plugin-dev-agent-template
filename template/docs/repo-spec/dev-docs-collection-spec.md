# 开发者文档收录规范(dev-docs-collection)

定义把官方仓库 `docs/user/develop/` 收录进 `docs/dsh-dev-docs/<dsh 版本>/` 的流程、核对口径与保留策略。

## 收录流程

1. 确认目标 dsh 版本与其官方 tag(`dsh-v<版本>`)。
2. 下载该 tag 下 `docs/user/develop/` 的全部 `.md`、`.zh.md` 与 `.i18n.yaml`,只覆盖该路径,不下载指向仓库其他位置的内容。
3. 逐字节核对:与官方 tag 原文完全一致才视为收录成功,不得改动正文;核对按文件逐个进行。
4. 与上一份快照逐文件比对,记录有变更的篇目与变更摘要。
5. 编写本地索引 `index.agent.md`(面向 Agent 的速查)与 `index.zh.md`(人类索引),写明版本、官方 tag、上游文件数、与上一份快照的差异、适用版本说明(可为精确版本或区间)。
6. 同步所有记录快照清单的位置:`tag-release-spec.md` 的支持范围段与收录依据段、`docs/dsh-dev-docs/README.md` 的总览表、根目录 `README.md` 与 `README_en-US.md` 的快照与支持范围说明、`init-prompt.md` 的快照列表与默认支持范围;模板仓库自身还须同步根目录 `AGENTS.project.md` 的相应已启用章节。

## 索引要求

- 每个版本目录必须同时含 `index.agent.md` 与 `index.zh.md`;二者为本地编写内容,不属于上游文件,不计入上游文件数(当前实测每版为上游 30 个文件 + 本地索引 2 个 = 32 个文件,实际以该版收录计数为准)。
- 索引内的相对链接必须指向本目录内实际存在的文件。
- 索引不得以路径引用已删除的版本目录;历史对比只写版本号与差异结论。

## 保留策略

- 保留最新快照,以及说明支持范围分段边界所需的相邻快照;新增快照前先确认旧快照是否仍需保留。
- 删除快照时,同步修正所有引用它的文档:各版索引、根目录 `README.md` 与 `README_en-US.md`、`init-prompt.md`、`tag-release-spec.md`、`docs/dsh-dev-docs/README.md`;模板仓库自身还须同步根目录 `AGENTS.project.md` 的相应已启用章节。
- 收录目录属于 git 追踪范围,随模板分发;上游 `.i18n.yaml` 原样保留,不改写。
