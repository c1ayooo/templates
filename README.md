> **这是 4zrcin 的一部分。** 本仓是 [chainreactors/templates](https://github.com/chainreactors/templates) 的 fork，`master` 同时是 4zrcin 的两类远程源：内置规则（指纹与 POC，引擎在编译期读取、生成资源包、编进 `cyber-scan`）与世界知识（`entries/`）。4zrcin 在构建期从 `master` 拉取，运行期按提交热更新，都不需要再选分支。七个仓怎么分工见 [4zrcin 的仓库地图](https://github.com/c1ayooo/4zrcin#仓库地图)。以下为上游的 README。

# templates

chainreactors 工具链的通用模板仓库，为 [gogo](https://github.com/chainreactors/gogo)、[spray](https://github.com/chainreactors/spray)、[zombie](https://github.com/chainreactors/zombie)、[found](https://github.com/chainreactors/found) 提供统一的配置与规则。

## 目录结构

```
├── templates_gen.go            # 模板生成器，将 YAML/规则打包为嵌入式二进制数据
├── templates_gen_test.go
├── port.yaml                   # 端口与服务映射配置
├── workflows.yaml              # gogo workflow 编排
├── extract.yaml                # 通用正则提取器（js/url 爬取）
│
├── fingers/                    # 指纹识别规则
│   ├── http/                   # HTTP 指纹（13 个分类）
│   │   ├── cdn.yaml            # CDN
│   │   ├── cloud.yaml          # 云服务
│   │   ├── cms.yaml            # CMS
│   │   ├── component.yaml      # 组件
│   │   ├── device.yaml         # 设备
│   │   ├── language.yaml       # 语言/框架
│   │   ├── mail.yaml           # 邮件
│   │   ├── oa.yaml             # OA 办公
│   │   ├── spray.yaml          # spray 专用
│   │   ├── supply.yaml         # 供应链
│   │   ├── waf.yaml            # WAF
│   │   └── ...
│   └── socket/                 # TCP 指纹
│       └── tcpfingers.yaml
│
├── neutron/                    # neutron 漏洞检测 POC（83 个）
│   ├── login/                  # 默认口令/弱口令检测（40+）
│   ├── spring/                 # Spring 系列漏洞
│   ├── weblogic/               # WebLogic 漏洞
│   ├── vmware/                 # VMware/vCenter 漏洞
│   └── ...                     # bigip, gitlab, grafana, tomcat 等
│
├── spray/                      # spray 目录扫描工具配置
│   ├── common.yaml             # 通用配置
│   ├── dict/                   # 字典文件（14 个，admin/cgi/java/swagger 等）
│   ├── rule/                   # 变换规则（authbypass/extbypass/filebak）
│   └── proton/                 # 响应内容提取规则（45 个）
│       ├── cloud/              # 云 AK/SK 泄露（aliyun/aws/tencent 等）
│       ├── crawl/              # URL/JS 提取
│       ├── credential/         # 凭据泄露（password/jwt/rsa-key 等）
│       ├── info-leak/          # 信息泄露（email/phone/ip/idcard 等）
│       └── token/              # Token/API Key 泄露
│
├── found/                      # found 敏感文件/凭据发现工具配置
│   ├── auto/                   # 按 OS 分类的敏感路径（linux/windows/darwin）
│   ├── filters/                # 扫描过滤规则（扩展名/目录排除）
│   ├── keys/                   # API Key/凭据检测规则（159 个）
│   └── spray/                  # 响应内容提取规则（36 个）
│
├── services/                   # zombie 服务交互模板（75 个）
│   ├── ftp/                    # FTP 敏感文件读取
│   ├── ldap/                   # LDAP 用户枚举
│   ├── mssql/                  # MSSQL 提权/信息收集/持久化（19 个）
│   ├── mysql/                  # MySQL UDF/文件读取/哈希提取
│   ├── oracle/                 # Oracle 提权/调度执行
│   ├── postgresql/             # PostgreSQL RCE/大对象读写
│   ├── redis/                  # Redis 写 webshell/SSH key/crontab
│   ├── smb/                    # SMB 共享枚举
│   ├── ssh/                    # SSH 凭据/信息收集/Docker 逃逸
│   └── ...                     # memcached, mongodb
│
└── zombie/                     # zombie 爆破工具配置
    ├── default.yaml            # 默认配置
    ├── keywords.yaml           # 关键词字典
    ├── rule/                   # 密码变换规则（rockyou/weakpass）
    └── loot/                   # 后渗透数据提取规则（10 个）
        ├── loot-bank-card.yaml
        ├── loot-cloud-credential.yaml
        ├── loot-connection-string.yaml
        └── ...                 # email, id-card, jwt, password-hash, phone, private-key, internal-ip
```

## 工具对应关系

| 工具 | 使用的模板 | 构建参数 |
|------|-----------|---------|
| gogo | `fingers/`, `neutron/`, `port.yaml`, `workflows.yaml`, `extract.yaml` | `-need gogo` |
| spray | `spray/`, `extract.yaml`, `found/keys/`, `port.yaml` | `-need spray` |
| zombie | `zombie/`, `neutron/login/`, `services/`, `port.yaml`, `fingers/` | `-need zombie` |
| found | `found/` | `-need found` |

## 使用

模板通过 `templates_gen.go` 打包为压缩后的二进制数据，嵌入到对应工具中。

支持两种模式：
- **legacy 模式**（默认）：生成 base64 编码的 Go 源文件
- **embed 模式**（`-embed`）：生成 `go:embed` 指令 + `.bin` 文件

参数：
- `-t` 模板目录路径（默认 `.`）
- `-o` 输出文件名（默认 `templates.go`）
- `-need` 指定构建目标（`gogo`/`spray`/`zombie`/`found`，或逗号分隔的 key 列表）
- `-embed` 使用 `go:embed` 模式

示例（gogo）：

```go
//go:generate go run templates/templates_gen.go -t templates -o pkg/templates.go -need gogo
package main

import "github.com/chainreactors/gogo/v2/cmd"

func main() {
	cmd.Gogo()
}
```

示例（spray，embed 模式）：

```go
//go:generate go run templates/templates_gen.go -t templates -o pkg/templates.go -need spray -embed
```

## 给 4zrcin 新增 POC、指纹或知识

三类内容都在这个 `master` 分支上，直接改、直接推，不需要开分支：

| 内容 | 放在哪 | 文件格式 |
| --- | --- | --- |
| POC | `neutron/<分类>/<名字>.yml` | nuclei 风格的单个模板，带 `id` |
| 指纹 | `fingers/<分类>/<文件>.yaml` | YAML 列表，每条有 `name` 和 `rule` |
| 知识条目 | `entries/<id>.json` | 一个条目一个 JSON |

4zrcin 在构建时从这个分支取内置数据，运行时按提交同步同一个分支，所以只推这里就够。

### 新增 POC

1. 在 `neutron/` 下按分类放一个 `.yml`，分类目录用已有的（`login`、`spring`、`vmware`、`component`……），或者新建一个；子目录层级不限。
2. 模板必须有 `id`，只用字母、数字和 `. _ -`。同步后文件名就是 `pocs/<id>.yaml`，所以 `id` 在整个仓里要唯一。
3. 在 `finger:` 里写出这条 POC 要打的指纹名，名字来自 `fingers/`。扫描是先识别指纹、再按指纹挑 POC：模板只会在命中的指纹出现在它的 `finger:` 里时被选中（每个指纹默认最多 20 条）。不写 `finger:` 的模板，只有在目标一个指纹都没识别出来、又开了全量 POC 的情况下才会跑。

```yaml
id: example-spring-cloud-lfi
finger:
  - spring-cloud-hystrix
info:
  name: Spring Cloud Directory Traversal
  author: harshbothra_
  severity: medium
  tags: spring-cloud

http:
  - method: GET
    path:
      - '{{BaseURL}}/a/b/%252f..%252fetc/passwd'
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: regex
        regex:
          - "root:.*:0:0:"
```

### 新增指纹

1. 在 `fingers/<分类>/` 下新建或追加一个 `.yaml`，分类只有一层，用已有的（`http/cms.yaml`、`http/component.yaml`、`http/waf.yaml`……）或新建。
2. 文件是 YAML 列表，每条有 `name` 和 `rule`。不写 `protocol` 的按 HTTP 处理，放在 `fingers/socket/` 下的按 TCP。
3. 指纹的 `name` 就是 POC 里 `finger:` 要引用的名字。

```yaml
- name: example-cdn
  rule:
    - regexps:
        body:
          - fastcdn.org
```

### 新增知识条目

1. 新建 `entries/<id>.json`，文件名和正文里的 `id` 必须一致（下面的例子对应 `entries/example-sqli.json`）。`id` 只能用小写字母、数字、短横线和下划线，最长 120 个字符。
2. 必填：`id`、`title`（一句话标题）、`description`（检索用的摘要）、`detail`（事实正文），以及 `source` 或 `source_refs` 至少一个。
3. 建议写上：`commands`（只用于验证事实的命令）、`tags`、`applicability`、`created_at` / `updated_at`。

```json
{
  "id": "example-sqli",
  "title": "SQL 注入判据与数据库方言差异",
  "description": "关系型数据库注入点的确认判据、方言特征与读写前置条件",
  "detail": "判据：单引号使响应报错或长度、状态码变化；1=1 与 1=2 返回行数不同；……",
  "commands": [
    "curl -s 'http://T/item?id=1%27' -o /dev/null -w '%{http_code} %{size_download}'"
  ],
  "tags": ["sqli", "web"],
  "source": "经验/sqlmap",
  "created_at": "2026-10-15T13:44:05Z"
}
```

这里收的是事实特征：适用版本、默认端点、协议行为、判据和限制。不收攻击步骤、工具教程、客户材料、凭据或私有地址，执行流程由模型决定。

### 推送前检查

- `neutron/` 和 `fingers/` 里只放对应的规则文件。同步会逐个文件校验，有一个文件不合格，这一趟同步整批失败，上一版内容保持不动。
- 条目用 `jq -e . entries/*.json` 确认能解析，并核对来源写得对不对。
- 指纹和 POC 的 `id`、`name` 不要和已有的重复。

### 推送之后

- **运行中的实例**：4zrcin 每 6 小时自动检查这个分支，也可以在控制台「知识」页对知识源或规则源点「立即同步」。知识条目同步后马上能检索到；POC 和指纹进的是规则库，扫描节点在下次启动时加载，要立刻用上就在没有任务运行时重启一次实例。
- **下一个二进制**：4zrcin 仓执行 `make kb-fetch KB_COMMIT=1` 后重新构建，内置知识条目随之更新；引擎仓把 `tools/templates` 子模块指到新提交并执行 `go generate ./tools/resources ./tools/proton/resources`，POC 和指纹随之编进 `cyber-scan`。
