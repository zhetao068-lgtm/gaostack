# 稿栈 GaoStack

[中文](#中文) | [English](#english)

## 中文

**给公众号编辑的私有稿件工作台。** 手机和电脑都能写稿、换封面、预览正文。接入有发布权限的公众号后，可逐篇提交并查微信回执。

- 支持导入 TXT、Markdown 和 JSON，校验长文拆分前后是否一致。
- 通过官方公众号接口逐篇发布，保存提交编号和公开链接。图文所需权限以账号后台为准。
- 账号密钥仅在服务端使用，稿件库仅供部署者访问。发表默认关闭，启用后也需要逐篇确认。

**制作日常** · [换一张封面，走一遍写稿流程](docs/devlog/2027-01-02-cover-and-preview.md)

**喜欢稿栈？** [了解如何支持项目](docs/support.md)。

## 运行和部署

1. 安装 Node.js 22.13 或更新版本，运行 `npm run build` 和 `npm test`。
2. 用 Cloudflare Workers 绑定一个新的 D1 数据库。复制 `wrangler.example.toml` 为 `wrangler.toml`，填写数据库 ID 和你控制的 HTTPS 域名，设置该域名的 Worker 路由。将该文件留在本机。
3. 通过部署端的密钥管理设置 `ACCESS_PASSWORD`。使用密码管理器生成 32 字符或更长的高熵密码，允许字符为字母、数字、下划线和连字符。浏览器弹出登录时，用户名填写 `editor`。
4. 使用 Wrangler 为该数据库应用 `drizzle/` 中的迁移并部署构建产物。在公开网络使用时，请给登录失败流量设置边缘限速，团队使用时在外层部署身份网关。
5. 需要发表时，再配置服务端密钥 `WECHAT_APP_ID`、`WECHAT_APP_SECRET`，将 `ENABLE_PUBLISH` 改为 `true` 并部署。先核对公众号接口权限和服务端 IP 白名单。发布中的稿件请通过回执查询核对。

前端和接口都需要访问密码。运行时没有统计代码、追踪脚本或外部字体。正文与图片保存在部署者的数据库内。下载稿件会在访问者设备上产生本地副本。

## 技术文章

- [一次点击，如何避免发两次](docs/01-publish-once.md)
- [公开代码，为什么还需要锁住工作台](docs/02-private-runtime.md)
- [长文拆分如何保留每个字符](docs/03-lossless-splitting.md)
- [为什么请求体上限要按字节算](docs/04-request-byte-limits.md)
- [封面上传前，浏览器做了什么](docs/05-cover-processing.md)
- [纯文本稿件如何转换成微信图文](docs/06-plain-text-to-wechat.md)
- [写接口为何检查请求来源](docs/07-write-request-origin.md)
- [拒绝访问时，响应头也需要保护信息](docs/08-private-response-headers.md)
- [编辑器如何发现未保存的改动](docs/09-unsaved-editor-changes.md)
- [文档更新也经过同一条检查流水线](docs/10-documentation-ci.md)
- [一个忙碌标记如何约束界面操作](docs/11-ui-operation-guard.md)
- [导入文件为何先进入编辑器](docs/12-import-before-save.md)
- [构建脚本怎样把工作台装进一个入口](docs/13-worker-build-entry.md)
- [为什么已有密钥还需要发表开关](docs/14-publish-feature-gate.md)
- [搜索稿件如何改变列表](docs/15-local-library-search.md)
- [导出按钮保存的是当前表单](docs/16-current-form-export.md)
- [本地测试怎样模拟数据库接口](docs/17-local-database-adapter.md)
- [配置不完整时，入口怎样返回错误](docs/18-configuration-entry-checks.md)
- [微信请求失败后，程序怎样给出提示](docs/19-wechat-request-errors.md)
- [保存草稿时，哪些字段会被接受](docs/20-draft-validation.md)
- [稿件列表为何只读取元数据](docs/21-list-projection.md)
- [关闭自动执行后，旧接口怎样回应](docs/22-retired-automation-routes.md)
- [切换手机工作台时，焦点去了哪里](docs/23-mobile-view-focus.md)
- [同一段正文，为什么有三种长度](docs/24-editor-character-count.md)
- [长文另存后，每篇分稿带走哪些字段](docs/25-split-draft-fields.md)
- [阅读预览如何显示当前编辑内容](docs/26-local-reading-preview.md)
- [复制稿件时，第一次保存会写到哪里](docs/27-copy-as-new-draft.md)
- [稿件库怎样区分空列表和读取失败](docs/28-library-empty-states.md)
- [为什么有发表记录的稿件不能直接改正文](docs/29-draft-edit-lock.md)
- [查公众号回执时，哪些结果会改变发表状态](docs/30-publication-receipt-outcomes.md)
- [手机和桌面的保存按钮怎样共用一个表单](docs/31-shared-save-form.md)
- [回执、历史排期和历史演练取哪些稿件](docs/32-record-tab-membership.md)
- [取消历史排期时，稿件怎样回到草稿](docs/33-cancel-historical-queue.md)
- [移除封面后，什么时候才会保存到稿件库](docs/34-remove-draft-cover.md)
- [更改分篇长度后，为什么要重新生成预览](docs/35-split-preview-reset.md)
- [保存请求成功后，为什么界面还要重新读取稿件](docs/36-save-and-readback.md)
- [接口返回错误时，编辑器从哪里取得提示](docs/37-client-response-decoding.md)
- [操作失败时，提示为何出现在不同位置](docs/38-feedback-placement.md)
- [稿件列表按更新时间排序时，SQLite 怎样使用索引](docs/39-library-query-index.md)
- [一个汉字跨越两个数据块时，请求体怎样解码](docs/40-streamed-json-decoding.md)
- [发表请求报错后，为什么还要打开原稿](docs/41-publication-readback.md)
- [打开一篇稿件时，接口怎样附上发表记录](docs/42-draft-detail-response.md)
- [载入示例后，稿件什么时候进入云端库](docs/43-sample-draft-lifecycle.md)
- [稿件库不可用时，为什么工作台页面还能打开](docs/44-static-assets-without-storage.md)
- [封面压缩结束后，浏览器怎样释放位图](docs/45-cover-bitmap-cleanup.md)

这些是基于仓库实现和本地测试的工程文章。安全边界与部署注意事项见 [SECURITY.md](SECURITY.md)。

## English

**GaoStack is a self-hosted editorial workspace for WeChat Official Accounts.** Write and preview articles, add covers, and check publication results from a phone or computer.

- Import plain text, Markdown, or JSON. Split long articles without losing any text.
- Submit articles individually through the official WeChat API. Track the submission ID and retrieve the public article link after WeChat confirms publication.
- Keep drafts behind HTTPS and password authentication. WeChat credentials stay on the server, and publishing is disabled by default.

**Dev log (Chinese)** · [Try the draft cover and preview workflow](docs/devlog/2027-01-02-cover-and-preview.md)

**Find GaoStack useful?** [Support the project](docs/support.md).

### Build and deploy

1. Install Node.js 22.13 or newer. Run `npm run build` and `npm test`.
2. Create a Cloudflare D1 database for the Worker. Copy `wrangler.example.toml` to `wrangler.toml`, enter the database ID and an HTTPS domain you control, and configure the Worker route. Keep your populated configuration out of version control.
3. Set the `ACCESS_PASSWORD` deployment secret to a strong, randomly generated password of at least 32 characters. Use letters, numbers, hyphens, or underscores. In the browser sign-in prompt, enter `editor` as the username.
4. Apply the migrations in `drizzle/` with Wrangler and deploy the build. Rate-limit failed sign-ins at the edge. For a team deployment, use an identity gateway.
5. To enable publication, set the server secrets `WECHAT_APP_ID` and `WECHAT_APP_SECRET`, set `ENABLE_PUBLISH` to `true`, and redeploy. Check the account's API permissions and server IP allowlist in WeChat first. Each article still requires confirmation.

The interface and API both require authentication. GaoStack does not load analytics, trackers, or external fonts. Drafts and covers are stored in your database. Downloaded drafts are saved on the visitor's device.

### Engineering notes

The notes below are currently written in Chinese:

- [How GaoStack prevents duplicate submissions](docs/01-publish-once.md)
- [Why a public repository still needs a private workspace](docs/02-private-runtime.md)
- [How splitting preserves the original text](docs/03-lossless-splitting.md)
- [Why request size limits use bytes](docs/04-request-byte-limits.md)
- [How the browser processes cover images](docs/05-cover-processing.md)
- [How plain text becomes a WeChat article](docs/06-plain-text-to-wechat.md)
- [Why writes check the request origin](docs/07-write-request-origin.md)
- [Privacy headers on rejected requests](docs/08-private-response-headers.md)
- [Detecting unsaved editor changes](docs/09-unsaved-editor-changes.md)
- [How documentation changes run through CI](docs/10-documentation-ci.md)
- [Guarding asynchronous UI operations](docs/11-ui-operation-guard.md)
- [Why imported files open in the editor first](docs/12-import-before-save.md)
- [How the Worker build creates one entrypoint](docs/13-worker-build-entry.md)
- [Why publishing needs an explicit switch](docs/14-publish-feature-gate.md)
- [How local library search filters drafts](docs/15-local-library-search.md)
- [Exporting the current editor form](docs/16-current-form-export.md)
- [Adapting SQLite for local request tests](docs/17-local-database-adapter.md)
- [Validating configuration at the request entrypoint](docs/18-configuration-entry-checks.md)
- [How upstream WeChat errors become actionable messages](docs/19-wechat-request-errors.md)
- [Which draft fields are accepted on save](docs/20-draft-validation.md)
- [Why the article list reads metadata](docs/21-list-projection.md)
- [How retired automation routes respond](docs/22-retired-automation-routes.md)
- [Where focus goes when switching mobile views](docs/23-mobile-view-focus.md)
- [Why one draft has three different lengths](docs/24-editor-character-count.md)
- [Which fields carry over to split drafts](docs/25-split-draft-fields.md)
- [How reading preview displays the current draft](docs/26-local-reading-preview.md)
- [Where the first save of a copied draft goes](docs/27-copy-as-new-draft.md)
- [How the library distinguishes empty results from load failures](docs/28-library-empty-states.md)
- [Why publication records lock draft edits](docs/29-draft-edit-lock.md)
- [Which receipt outcomes change publication state](docs/30-publication-receipt-outcomes.md)
- [How mobile and desktop save buttons share a form](docs/31-shared-save-form.md)
- [How the records tabs select articles](docs/32-record-tab-membership.md)
- [How canceling a historical queue entry restores a draft](docs/33-cancel-historical-queue.md)
- [When removing a cover updates the draft library](docs/34-remove-draft-cover.md)
- [Why a new split length calls for a fresh preview](docs/35-split-preview-reset.md)
- [Why saving is followed by reading the draft again](docs/36-save-and-readback.md)
- [Where the editor gets API error messages](docs/37-client-response-decoding.md)
- [How the editor places action feedback](docs/38-feedback-placement.md)
- [How SQLite uses an index to order the draft list](docs/39-library-query-index.md)
- [How streamed JSON decodes a character across chunks](docs/40-streamed-json-decoding.md)
- [Why the editor reopens a draft after a publication error](docs/41-publication-readback.md)
- [How draft details include publication records](docs/42-draft-detail-response.md)
- [When a sample draft enters the cloud library](docs/43-sample-draft-lifecycle.md)
- [Why the workbench can load while storage is unavailable](docs/44-static-assets-without-storage.md)
- [How the browser releases a bitmap after cover compression](docs/45-cover-bitmap-cleanup.md)

See [SECURITY.md](SECURITY.md) for deployment safeguards and reporting security issues.
