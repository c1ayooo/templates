# templates — 4zrcin 的内置规则源

## 这个仓是什么

[chainreactors/templates](https://github.com/chainreactors/templates) 的 fork。4zrcin 的内置规则从这里出：引擎在编译期读取、生成资源包、编进 `cyber-scan`。维护分支是 `4z/rules`，fork 的 `master` 保持是上游的镜像。在 4zrcin 里的位置见 [仓库地图](https://github.com/c1ayooo/4zrcin#仓库地图)。

## 动手前必读

`README.md`（上游写的目录结构）；这些规则怎么被用：[4zrcin 的规则文档](https://github.com/c1ayooo/4zrcin/blob/main/docs/rules.md)。

## 硬规则

- 自己的规则加在 `4z/rules` 上。不改写上游已有的规则文件；要改一条上游的规则，另存为自己的文件。
- 格式与目录跟上游一致：指纹是 YAML 列表，按分类放在 `fingers/<分类>/`；POC 是 nuclei 风格的单个模板，放在 `neutron/`。
- 引擎仓的子模块 `tools/templates` 钉着本仓的一个提交。规则改了之后，要让引擎更新子模块指针并重跑 `make resources`，规则才进得了节点。
- 带凭据、内网地址或真实目标的规则不许提交。

## 取向

同上游 cyber-harness 的 [AGENTS.md](https://github.com/chainreactors/cyber-harness/blob/master/AGENTS.md)：宁删不加抽象。

## 交付纪律

提交信息写清改了哪些规则、为什么。本仓没有构建步骤；改了规则就在引擎那边重跑生成与扫描回归，结果写进提交说明。
