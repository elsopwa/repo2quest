# Repo2Quest

**Pitch:** Turn a public GitHub repository into a contributor quest.

把一个公开的 GitHub 仓库变成一份贡献者任务：仓库摘要、顶层结构、阅读顺序、小测验，以及一段可以贴进 Grok 的说明提示。

单文件静态页，没有构建步骤，也没有自己的服务器。

## 它做什么

输入 `owner/repo` 或 GitHub 地址（也接受 `git@github.com:owner/repo.git`；URL 里仓库名之后的路径会忽略）。页面用未登录的 GitHub API 读取仓库信息、语言占比和文件树，然后给出：

- 仓库摘要和语言占比
- 按常见目录名分组的顶层地图
- 一份有顺序的阅读任务
- 最多四道、当场判分的小测验
- **Copy Grok prompt**：把带仓库上下文的提示复制到剪贴板

页面上有三个示例：`facebook/react`、`expressjs/express`、`twbs/bootstrap`。点下去会请求真实数据。

## 本地运行

在本目录：

```bash
python3 -m http.server 8080
```

打开 [http://localhost:8080](http://localhost:8080)。

也可以直接打开 `index.html`。有的浏览器会拦截 `file://` 页面的 API 请求。拦截时页面只显示错误，不会编一份任务。换上面的静态服务器，或其他静态托管，即可。

## 演示

截图和录像来自一次对 `expressjs/express` 的真实请求。星数和剩余额度会变。

![桌面：expressjs/express 的摘要、语言条，以及从 index.js 和 lib/ 开始的顶层地图](docs/screenshot-desktop.png)

![手机：选中示例后的表单和摘要](docs/screenshot-mobile.png)

![加载中：GitHub API 还没返回时，不展示任务](docs/screenshot-loading.png)

![找不到仓库时的 404。上一份任务会被清掉](docs/screenshot-error.png)

[11 秒录像](docs/walkthrough.webm)：空状态、空提交、加载、任务、测验反馈、复制提示，以及窄屏。仓库里没有 GIF。

## 边界

- **只读公开仓库。** 请求不带登录态（`credentials: "omit"`）。私有仓库会得到 GitHub 的 404 或拒绝，页面不会绕过。
- **未登录限额。** 每次任务最多 3 次 API 调用（仓库、语言、递归文件树）。未登录大约每 IP 每小时 60 次。摘要里能读到剩余次数时会写出来。触发限额是错误，不会改用缓存结果。
- **不编数据。** 网络失败、404 或超时，任务区保持空白。语言或文件树中途失败时，对应小节写明失败原因。
- **阅读任务和小测验是规则写的，不是 AI 生成。** 依据是文件名、一份固定的常见目录名表，以及 API 字段。页面上标着 “Heuristic, not AI-generated”。
- **Grok 只导出提示。** “Copy Grok prompt” 只复制文字。不调用 Grok，不需要、不保存、也不发送 API key。该节标着 “Prompt export only”。
- **地图是文件名分组，不是识别出来的架构。** “Library code”“Entry point” 来自固定名单。对不上的目录标成 “Top-level directory”，放在 “Other directories”。GitHub 截断文件树时会标明。目录下的名字是例子，不是完整列表。
- **Open issues 含 pull request**，因为用的是 GitHub 的 `open_issues_count`。

## 还没做

- 没有 Grok API，也没有自带密钥（BYOK）
- 不读私有仓库，没有 token，没有后端
- 没有带符号引用的代码导览，也没有 bug-hunt

## 接下来

1. 可选的自带密钥：密钥只留在浏览器里，不写入仓库。用来解释关键文件，并出与这个仓库有关的题。
2. 带文件引用的阅读导览。
3. 一个很小的首次贡献模式：指出一处适合新人的改动。
