# scoop-neo

Scoop 自定义 bucket，基于 [ScoopInstaller/Main](https://github.com/ScoopInstaller/Main) 的 `bin/` 与 GitHub Actions 模板维护。

当前应用：

| 应用  | Manifest                                 | 上游                                                |
| ----- | ---------------------------------------- | --------------------------------------------------- |
| Argus | [`bucket/argus.json`](bucket/argus.json) | [Ray-lea/Argus](https://github.com/Ray-lea/Argus)   |
| Arke  | [`bucket/arke.json`](bucket/arke.json)   | [Koimsurai/Arke](https://github.com/Koimsurai/Arke) |

---

## 目录

- [scoop-neo](#scoop-neo)
  - [目录](#目录)
  - [用户：安装与升级](#用户安装与升级)
  - [维护者：你还需要做什么](#维护者你还需要做什么)
  - [版本自动更新原理](#版本自动更新原理)
  - [如何自定义 Bucket](#如何自定义-bucket)
    - [新增一个应用](#新增一个应用)
    - [手写版本时注意](#手写版本时注意)
  - [Manifest 语法（bucket/\*.json）](#manifest-语法bucketjson)
    - [元信息](#元信息)
    - [下载与架构](#下载与架构)
    - [安装结果](#安装结果)
    - [脚本钩子](#脚本钩子)
    - [版本检测与自动改写](#版本检测与自动改写)
      - [`checkver`](#checkver)
      - [`autoupdate`](#autoupdate)
    - [完整最小模板（GitHub Release 单文件）](#完整最小模板github-release-单文件)
  - [bin/ 脚本说明](#bin-脚本说明)
  - [GitHub Actions（.github/workflows）](#github-actionsgithubworkflows)
    - [要不要手动设置？](#要不要手动设置)
    - [各文件说明](#各文件说明)
      - [workflows](#workflows)
      - [其他 `.github` 文件](#其他-github-文件)
    - [与用户命令的关系（再强调）](#与用户命令的关系再强调)
  - [仓库结构](#仓库结构)
    - [维护时注意](#维护时注意)

---

## 用户：安装与升级

```powershell
# 添加本 bucket（将 URL 换成你的 GitHub 仓库地址）
scoop bucket add neo https://github.com/<OWNER>/scoop-neo

scoop install neo/argus
scoop install neo/arke
```

升级软件（两步缺一不可）：

```powershell
scoop update              # 1. git pull：同步 bucket 仓库里已被 CI 改过的 JSON
scoop update argus        # 2. 按新清单下载并安装该应用
# 或：scoop update *      # 升级所有已安装应用
```

说明：

- `scoop update`（不带应用名）更新的是 Scoop 自身和各 bucket 的 **git 仓库**，不会单独“去上游官网查版本”。
- 真正把 `bucket/*.json` 改成上游最新版的，是本仓库的 **Excavator**（或维护者本地跑 `checkver -u`）。
- 因此完整链路是：上游发版 → CI 改 JSON 并 push → 用户 `scoop update` → 用户 `scoop update $app`。

---

## 维护者：你还需要做什么

从 Main 克隆来的 `bin/` 与 workflows，**个人 bucket 一般不用改文件内容**即可工作。你需要确认的是环境侧条件：

| 事项                                     | 是否必须   | 说明                                                         |
| ---------------------------------------- | ---------- | ------------------------------------------------------------ |
| 仓库推到 GitHub                          | 必须       | Excavator 跑在 GitHub Actions 上                             |
| 仓库 Settings → Actions 已启用           | 必须       | Fork 后有时默认禁用，需手动打开                              |
| 手改 `bin/` / `*.yml` 内容               | 一般不需要 | 已指向本仓库 `bucket/`，可直接用                             |
| 为每个应用写好 `checkver` + `autoupdate` | 必须       | 没有这两段，CI 无法自动改版本                                |
| 配置 Secrets / 额外 Token                | 通常不需要 | 默认 `GITHUB_TOKEN` + `permissions.contents: write` 即可提交 |
| 改 `bin/auto-pr.ps1` 的 Upstream         | 不需要     | 那是给往官方 Main 提 PR 用的；本仓库靠 Excavator 直推        |

满足上表后：**不必再手动设置复杂的 workflow 参数**。把带 `.github/workflows/` 的仓库推上去，Actions 会按 yml 里的 `on:` 自动触发（定时 / PR / Issue 等）。也可在 GitHub → Actions → Excavator → Run workflow 手动跑一次。

日常维护新软件时只需：

1. 新增 `bucket/<name>.json`（含 `checkver` / `autoupdate`）
2. 本地试装通过后提交推送
3. 之后版本号交给 Excavator 或本地 `.\bin\checkver.ps1 <name> -u`

---

## 版本自动更新原理

这里的「自动更新」= **自动改写本仓库 `bucket/*.json` 中的 `version` / `url` / `hash`**，不是用户机器上的 `scoop update`。

```text
上游 GitHub Release 发布新版本
        │
        ▼
Excavator（每 4 小时）或本地：.\bin\checkver.ps1 * -u
        │  读取 checkver → 发现新版本
        │  按 autoupdate 模板改写 JSON
        ▼
git commit + push 到本仓库默认分支
        │
        ▼
用户：scoop update          → pull 到新 JSON
用户：scoop update $app     → 按新 JSON 升级软件
```

Manifest 中两段配置的分工：

| 字段         | 作用                                                   |
| ------------ | ------------------------------------------------------ |
| `checkver`   | **如何发现**上游最新版本号                             |
| `autoupdate` | 拿到新版本后 **如何改写** `url`（以及如何取新 `hash`） |

本地命令：

```powershell
.\bin\checkver.ps1 *          # 只检查，不改文件
.\bin\checkver.ps1 argus      # 检查单个应用
.\bin\checkver.ps1 argus -u   # 检查并写回 bucket/argus.json
.\bin\checkver.ps1 * -u       # 全部写回
```

`-u` / `-Update` 才会修改 JSON；改完后若是本地操作，需自行 commit / push。

---

## 如何自定义 Bucket

自定义 bucket 的本质：在 `bucket/` 下为每个软件放一份 JSON，文件名即应用名。

```text
bucket/argus.json  →  scoop install neo/argus
bucket/arke.json   →  scoop install neo/arke
```

### 新增一个应用

1. 新建 `bucket/<name>.json`
2. 填写 `version`、`description`、`homepage`、`license`、`architecture`（`url` + `hash`）、`bin` 等
3. 补上 `checkver` + `autoupdate`（否则只能手改版本）
4. 本地试装：

```powershell
scoop install .\bucket\<name>.json
scoop uninstall <name>
```

1. 可选：`.\bin\formatjson.ps1 <name>` 统一格式；`.\bin\checkver.ps1 <name>` 验证能检测到版本
2. 提交并推送

### 手写版本时注意

- `version` 与 `url` 里的版本号必须一致
- `hash` 用 SHA256，可计算：`scoop hash <url>`
- 下载后需要固定文件名时，用 URL 的 `#/新文件名` 语法（见下文）

---

## Manifest 语法（bucket/\*.json）

完整规范见官方 Wiki：[App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)。下面按本仓库常用字段说明。

### 元信息

| 字段          | 必填 | 含义与书写规则                                                                 |
| ------------- | ---- | ------------------------------------------------------------------------------ |
| `version`     | 是   | 当前清单版本号，字符串。不要带 `v` 前缀（tag 为 `v0.7.0` 时写 `0.7.0`）        |
| `description` | 建议 | 一句话说明                                                                     |
| `homepage`    | 建议 | 项目主页。`"checkver": "github"` 时会据此推断 GitHub 仓库                      |
| `license`     | 建议 | SPDX 标识，如 `MIT`、`AGPL-3.0-or-later`；也可为对象 `{ "identifier", "url" }` |
| `notes`       | 否   | 安装后提示。字符串或字符串数组；可写升级/卸载注意点                            |

### 下载与架构

| 字段           | 必填     | 含义与书写规则                                                    |
| -------------- | -------- | ----------------------------------------------------------------- |
| `url`          | 视情况   | 单架构时可放在根级；多架构放进 `architecture`                     |
| `hash`         | 是       | SHA256（可省略前缀）。也支持 `md5:` / `sha1:` / `sha512:` 前缀    |
| `architecture` | 多架构时 | 键为 `64bit` / `32bit` / `arm64`，值内再写各自的 `url`、`hash` 等 |

URL 技巧：

- `#/argus.exe`：下载后重命名，保证 `bin` / `shortcuts` 使用固定名
- 提取类安装包可在架构块或根级加 `extract_dir`、`extract_to`

本仓库 Argus 示例（节选）：

```json
"architecture": {
    "64bit": {
        "url": "https://github.com/Ray-lea/Argus/releases/download/v0.7.0/Argus_0.7.0_x64.exe#/argus.exe",
        "hash": "aab5684c060dbc1b5c0b484f1f2ffd3f479a34a2e5abd0d725035f9f32ccd4a6"
    },
    "arm64": {
        "url": "https://github.com/Ray-lea/Argus/releases/download/v0.7.0/Argus_0.7.0_arm64.exe#/argus.exe",
        "hash": "fd377a7ad06ce7d5dc8ac96c55410b735d25adee5b8f1dcc3ed652e583a4f2c2"
    }
}
```

### 安装结果

| 字段                               | 含义与书写规则                                                                        |
| ---------------------------------- | ------------------------------------------------------------------------------------- |
| `bin`                              | 暴露到 PATH 的可执行文件。字符串，或数组：`"a.exe"` / `["a.exe", ["a.exe", "alias"]]` |
| `shortcuts`                        | 开始菜单：`[["相对路径.exe", "显示名称"], ...]`                                       |
| `env_add_path`                     | 追加到 PATH 的目录（相对安装目录）                                                    |
| `env_set`                          | 安装时设置的环境变量对象                                                              |
| `persist`                          | 需要跨版本保留的文件/目录（放到 persist 目录并做 junction/链接）                      |
| `suggest` / `depends` / `requires` | 可选依赖、强制依赖、系统要求（如 `'64bit'`）                                          |

### 脚本钩子

值为字符串或字符串数组，在 Scoop 安装上下文中执行（可用 `$dir`、`$persist_dir`、`$version`、`$global` 等变量）。

| 字段                               | 时机        |
| ---------------------------------- | ----------- |
| `pre_install` / `post_install`     | 安装前 / 后 |
| `pre_uninstall` / `post_uninstall` | 卸载前 / 后 |

`arke.json` 用 `pre_uninstall` 在卸载前调用程序自身的清理逻辑，属于“有安装副作用时”的典型写法。

### 版本检测与自动改写

#### `checkver`

| 写法                                                        | 适用                                          |
| ----------------------------------------------------------- | --------------------------------------------- |
| `"checkver": "github"`                                      | `homepage` 是 GitHub 仓库，取最新 Release tag |
| `"checkver": { "github": "https://github.com/owner/repo" }` | homepage 不是仓库地址时显式指定               |
| `"checkver": { "url": "...", "regex": "..." }`              | 任意页面 + 正则；捕获组 1 为版本              |
| `"checkver": { "url": "...", "jsonpath": "..." }`           | JSON API                                      |
| `"checkver": { "url": "...", "xpath": "..." }`              | XML                                           |
| `"checkver": { "script": ["...", "..."] }`                  | 自定义 PowerShell，输出版本                   |

#### `autoupdate`

与当前 `architecture` / `url` 结构对应；用变量拼出新 URL：

| 变量                 | 含义                                          |
| -------------------- | --------------------------------------------- |
| `$version`           | `checkver` 得到的新版本                       |
| `$underscoreVersion` | 版本号中的 `.` 换成 `_`                       |
| `$dashVersion`       | `.` 换成 `-`                                  |
| `$cleanVersion`      | 去掉版本号中的非数字点字符等（按 Scoop 规则） |
| `$baseurl`           | 当前架构 url（去掉文件名）的目录              |
| `$url`               | 当前计算出的完整 url                          |
| `$matchHead` 等      | 来自 `checkver` 正则命名组                    |

Hash 自动获取常见写法：

```json
"hash": { "url": "$baseurl/SHA256SUMS.txt" }
```

```json
"hash": { "url": "$url.sha256" }
```

若省略 `hash`，checkver 更新时会下载安装包计算。上游提供 checksum 时优先写 `hash.url`，更快也更稳。

本仓库模式对比：

- **Argus**：同目录 `SHA256SUMS.txt` + `$baseurl`
- **Arke**：每个二进制旁的 `arke-$version.exe.sha256`

模板必须与 Release 资源**真实文件名**一致（`Argus_$version_x64` 与 `arke-$version` 不能混用）。

### 完整最小模板（GitHub Release 单文件）

```json
{
  "version": "1.0.0",
  "description": "短描述",
  "homepage": "https://github.com/owner/repo",
  "license": "MIT",
  "architecture": {
    "64bit": {
      "url": "https://github.com/owner/repo/releases/download/v1.0.0/app-1.0.0-x64.exe#/app.exe",
      "hash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }
  },
  "bin": "app.exe",
  "shortcuts": [["app.exe", "App"]],
  "checkver": "github",
  "autoupdate": {
    "architecture": {
      "64bit": {
        "url": "https://github.com/owner/repo/releases/download/v$version/app-$version-x64.exe#/app.exe"
      }
    }
  }
}
```

---

## bin/ 脚本说明

这些脚本从 Scoop Main bucket 拷来，本身几乎不含业务逻辑：设置 `SCOOP_HOME`，调用 **本机已安装 Scoop** 里同名工具，并把 `-Dir` 指到本仓库的 `bucket/`。

因此使用前需已安装 Scoop（`scoop prefix scoop` 可用）。

| 脚本                   | 作用                                                 | 常用示例                                                                                            |
| ---------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `checkver.ps1`         | 按 manifest 的 `checkver` 查上游版本；`-u` 写回 JSON | `.\bin\checkver.ps1 *` / `.\bin\checkver.ps1 argus -u`                                              |
| `checkhashes.ps1`      | 下载（或按 url）核对 manifest 中的 hash 是否正确     | `.\bin\checkhashes.ps1 argus`                                                                       |
| `checkurls.ps1`        | 检查 manifest 里的 URL 是否可访问                    | `.\bin\checkurls.ps1 *`                                                                             |
| `formatjson.ps1`       | 按 Scoop 风格格式化 JSON                             | `.\bin\formatjson.ps1 argus`                                                                        |
| `missing-checkver.ps1` | 列出缺少 `checkver` 的应用                           | `.\bin\missing-checkver.ps1`                                                                        |
| `auto-pr.ps1`          | 检查更新后向上游仓库开 PR                            | 默认 Upstream 为 `ScoopInstaller/Main:master`，**个人 bucket 通常不用**；Excavator 已负责直推本仓库 |
| `test.ps1`             | 用 Pester 跑 bucket 测试（CI 会调用）                | 由 `ci.yml` 触发；本地需 `BuildHelpers`、`Pester` 模块                                              |

个人维护最常用的只有：`checkver.ps1`、`formatjson.ps1`、`checkhashes.ps1` / `checkurls.ps1`。

---

## GitHub Actions（.github/workflows）

### 要不要手动设置？

**一般不用单独“配置” workflow。** yml 已在仓库里时：

1. 推送到 GitHub
2. 确认仓库 **Actions 已启用**
3. 按各文件的 `on:` 自动运行

无需再在网页上新建 workflow。若 Fork 自其他仓库，到 **Settings → Actions → General** 允许 Actions 即可。Excavator 已声明 `permissions.contents: write`，用默认 `GITHUB_TOKEN` 就能把更新后的 JSON 提交回默认分支，通常**不必**再加 PAT。

想立刻验证时：GitHub 仓库页 → **Actions** → **Excavator** → **Run workflow**。

### 各文件说明

#### workflows

| 文件                                                     | 触发                                 | 作用                                                                                          | 个人 bucket          |
| -------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------- | -------------------- |
| [`excavator.yml`](.github/workflows/excavator.yml)       | 每 4 小时 + 手动                     | 对 `bucket/` 跑 checkver；有新版本则**改 JSON 并 commit**（`SKIP_UPDATED: 1` 跳过已是最新的） | **保留，核心**       |
| [`ci.yml`](.github/workflows/ci.yml)                     | push / PR / 手动                     | 检出 Scoop 核心 + 本 bucket，跑 `bin/test.ps1`                                                | 建议保留             |
| [`pull_request.yml`](.github/workflows/pull_request.yml) | PR 打开；或 PR 评论以 `/verify` 开头 | Scoop 官方 PR 机器人（校验 hash 等）                                                          | 有协作者提 PR 时有用 |
| [`lint-pr.yml`](.github/workflows/lint-pr.yml)           | PR 标题变更                          | 校验 PR 标题是否符合 Scoop 约定                                                               | 可选                 |
| [`issues.yml`](.github/workflows/issues.yml)             | Issue 打开或打上 `verify` 标签       | Issue 机器人（如自动修 hash）                                                                 | 可选                 |

以上除 CI 自建步骤外，多依赖 [`ScoopInstaller/GithubActions`](https://github.com/ScoopInstaller/GithubActions)，与官方 bucket 行为一致。

#### 其他 `.github` 文件

| 文件                                       | 作用                                                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [`dependabot.yml`](.github/dependabot.yml) | 每周检查 GitHub Actions 依赖是否过期并提 PR                                                                   |
| [`stale.yml`](.github/stale.yml)           | 继承 Scoop 组织的 stale 配置（关闭长期无活跃 Issue/PR）；个人仓库若未用组织配置，可能不生效，可忽略或自写规则 |

### 与用户命令的关系（再强调）

| 动作                          | 谁执行                         | 结果             |
| ----------------------------- | ------------------------------ | ---------------- |
| 改 `bucket/*.json` 的版本字段 | Excavator / 本地 `checkver -u` | 仓库里的清单变新 |
| `scoop update`                | 用户                           | pull bucket 仓库 |
| `scoop update $app`           | 用户                           | 按新清单升级软件 |

---

## 仓库结构

```text
scoop-neo/
├── bucket/                      # 应用清单（*.json）——自动更新会改这里的文件
│   ├── argus.json
│   └── arke.json
├── bin/                         # 本地维护脚本（包装 Scoop 自带工具）
│   ├── checkver.ps1
│   ├── checkhashes.ps1
│   ├── checkurls.ps1
│   ├── formatjson.ps1
│   ├── missing-checkver.ps1
│   ├── auto-pr.ps1
│   └── test.ps1
├── .github/
│   ├── workflows/
│   │   ├── excavator.yml        # 定时自动更新 manifest
│   │   ├── ci.yml
│   │   ├── pull_request.yml
│   │   ├── lint-pr.yml
│   │   └── issues.yml
│   ├── dependabot.yml
│   └── stale.yml
└── README.md
```

### 维护时注意

- `autoupdate` 的 URL 模板必须与上游 Release 资源命名一致。
- 上游改名或不再提供 checksum 时，同步改 `autoupdate`，否则 Excavator 会失败。
- 仅改版本不够应对的破坏性变更（安装布局、卸载逻辑等），仍需手改 `bin` / `pre_uninstall` 等字段。
- `bin/` 与 workflows 来自 Main 模板，**不要随意改 `-Dir` 指向**；个人 bucket 几乎只需扩展 `bucket/`。
