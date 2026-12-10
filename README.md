# 4zrcin 世界知识源

本仓的 `4z/kb` 分支是 4zrcin 世界知识的维护源。4zrcin 仓库不再保存知识条目 JSON，只保留构建暂存目录。

两种消费方式：

- **构建期**：`make kb-fetch KB_COMMIT=1` 从本分支全量拉取到 `internal/kb/assets/entries`，下一次 `go build` 把条目编进二进制的内置层。
- **运行期**：控制台的知识源同步从本分支拉取到实例的 `<data>/kb/remote`，按提交热更新；设置项默认仓库 `c1ayooo/templates`、分支 `4z/kb`。

## 目录

```
entries/
  kb001.json
  kb002.json
  ...
```

只有扁平的 `entries/<id>.json`（或仓库根目录的 `<id>.json`）会被同步。README、隐藏文件和嵌套目录不进入知识库。文件名必须与正文的 `id` 一致。

## 条目格式

必填字段：

- `id`：稳定标识，只允许字母、数字、点、下划线和短横线；文件名与它一致。
- `title`：一句话标题。
- `description`：检索用的摘要。
- `detail`：事实正文，写判据、适用版本、默认端点、限制和常见坑。

建议字段：

- `commands`：只用于验证事实的命令数组。
- `tags`：检索标签。
- `source`：来源说明；`source_refs`：可核对的链接。
- `applicability`：适用条件；`created_at` / `updated_at`：时间。

这里收事实特征，不收攻击步骤、工具教程、客户材料、凭据或私有地址。执行流程由模型和 Skill 决定。

## 修改流程

1. 在 `4z/kb` 分支编辑或新增 `entries/<id>.json`。
2. 运行 `jq -e . entries/*.json` 检查 JSON 可解析，并人工核对来源。
3. 提交并推送；提交信息写清新增、修改或删除了哪些条目以及原因。
4. 需要进入下个二进制时，在 4zrcin 仓执行 `make kb-fetch KB_COMMIT=1` 后重新构建；需要热更新时在控制台点「立即同步」。

`4z/rules` 分支仍是 4zrcin 的内置规则源（指纹与 POC）。本分支只服务世界知识，两者互不覆盖。
