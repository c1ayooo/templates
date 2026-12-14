# templates — 4zrcin 的规则源与世界知识源

## 这个仓是什么

[chainreactors/templates](https://github.com/chainreactors/templates) 的 fork。4zrcin 的内置规则从这里出：引擎在编译期读取、生成资源包、编进 `cyber-scan`。维护分支是 `master`，它同时承载世界知识 `entries/`；上游的更新合并进 `master`。在 4zrcin 里的位置见 [仓库地图](https://github.com/c1ayooo/4zrcin#仓库地图)。

## 动手前必读

`README.md`（上游的目录结构，以及给 4zrcin 新增 POC、指纹和知识的做法）；这些规则怎么被用：[4zrcin 的规则文档](https://github.com/c1ayooo/4zrcin/blob/main/docs/rules.md)。

## 硬规则

- 自己的规则直接加在 `master` 上。不改写上游已有的规则文件；要改一条上游的规则，另存为自己的文件。
- 格式与目录跟上游一致：指纹是 YAML 列表，按分类放在 `fingers/<分类>/`；POC 是 nuclei 风格的单个模板，放在 `neutron/`。
- 引擎仓的子模块 `tools/templates` 钉着本仓的一个提交。规则改了之后，要让引擎更新子模块指针并重跑 `make resources`，规则才进得了节点。
- 带凭据、内网地址或真实目标的规则不许提交。

## 取向

同上游 cyber-harness 的 [AGENTS.md](https://github.com/chainreactors/cyber-harness/blob/master/AGENTS.md)：宁删不加抽象。

## 交付纪律

提交信息写清改了哪些规则、为什么。本仓没有构建步骤；改了规则就在引擎那边重跑生成与扫描回归，结果写进提交说明。

## 世界知识

- `entries/<id>.json` 是 4zrcin 的世界知识条目，与规则分开维护。
- 只放事实特征：适用版本、默认端点、端口、协议行为、判据和限制。不放攻击步骤、工具教程或固定测试流程。
- 文件名与 `id` 一致；每个文件必须有非空的 `title`、`description`、`detail`。
- 改动一条已有条目时保持 `id` 稳定，除非确实要把它变成另一条知识。
- `source` 记录来源；能给出链接时放进 `source_refs`。没有来源的判断只作线索，不写成确定事实。
- 推送后，需要构建期生效就在 4zrcin 跑 `make kb-fetch KB_COMMIT=1` 再构建；需要运行期生效就在控制台执行一次同步。
