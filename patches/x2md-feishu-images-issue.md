# GitHub Issue 草稿（izscc/x2md）

建议发布位置：Issues（Feature Request / Bug Report）。若只想分享给其他用户，可改为 Discussions → Show and tell。

## 标题

Feishu images are not saved locally: remote links break in Obsidian（飞书图片无法本地化，Obsidian 中显示为 broken image）

## 正文

### 环境

- X2MD Windows Beta 4.2.9（`X2MD_Windows_Beta.zip`）
- Chrome 扩展 4.2.9
- Obsidian Vault，附件目录设置为 `_attachments`
- 飞书文档：`https://*.feishu.cn/docx/...` / `/wiki/...`

### 问题

一键保存飞书文档到 Obsidian 后，正文正常，但图片在 Obsidian 里无法显示。

生成的 Markdown 中图片保持为远程链接：

```md
![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/v2/cover/<token>/?...&mount_point=docx_image&...)
```

该接口需要飞书登录态；匿名请求返回 `401`。因此 Obsidian 无法加载图片，离线也不可用。

### 根因分析

1. `extension/feishu.js` 的采集结果中 `images: []` 为空，图片只写在 `article_content` 的 `![](url)` 里。
2. `app/core/save.ts` → `app/core/image-localizer.ts` 只读取 `data.images` 数组，不会解析正文 Markdown 中的图片链接，所以即使配置了 `download_images: true` 也不会下载飞书图片。
3. `app/core/safe-download.ts` 使用 Node 原生 HTTP 请求，不携带浏览器 Cookie，且仅允许公网地址；飞书图片接口返回 401，无法由桌面端直接下载。

因此，仅通过 `config.json` 中的 `download_images` / `image_attachment_path` / `image_embed_style` 无法解决飞书图片本地化。

### 已验证的本地修复方案（供参考）

利用 Chrome 扩展已有的 `downloads` 与 `cookies` 权限，由扩展在浏览器会话中下载图片，并在保存前把 Markdown 图片链接改写为 Obsidian 内链：

1. `extension/feishu.js`
   - 从 `article_content` 中提取飞书图片 URL；
   - 按 URL 哈希生成稳定文件名 `feishu-<hash>.png`；
   - 将 `![](url)` 改写为 `![[X2MD/feishu-<hash>.png]]`；
   - 通过 `chrome.runtime.sendMessage({ action: "download_feishu_images", ... })` 请求后台下载。
2. `extension/message_dispatcher.js`
   - 新增 `download_feishu_images` 动作。
3. `extension/background_runtime.js`
   - 用 `chrome.downloads.download` 带浏览器登录态下载到 `Downloads/X2MD/<filename>`，`conflictAction: "overwrite"`。

使用者可在 Obsidian 附件目录下建立指向 `Downloads/X2MD` 的目录联接（Windows junction），使 Obsidian 直接索引这些图片。

### 验证结果

在 Windows Beta 4.2.9 上实测：重新加载扩展并刷新飞书页面后，一键导出可在 Obsidian 中直接显示图片，离线可用。三个修改文件均通过 `node --check`。

### 局限与建议

- 当前实现依赖 Chrome 下载目录 + 目录联接；更理想的上游实现可能是：扩展用 `fetch(..., { credentials: "include" })` 取图后以 base64/二进制交给本地 API，由本地 API 按 `image_attachment_path` 写入 Vault。
- 该补丁修改扩展文件，x2md 升级可能被覆盖；希望上游能在飞书适配器中原生支持图片本地化。
- 如果想要的是多平台一致行为，也可考虑让 `image-localizer.ts` 支持解析正文 Markdown 中的图片 URL，并允许配置自定义请求头/Cookie（需注意安全边界）。

### 补丁

见附件 `x2md-feishu-images.patch`（包含 3 个文件的 unified diff）。

---

## 提交方式

当前本机 `gh` 未登录（`gh auth status` 提示未认证），因此尚未代为提交。可选：

1. 运行 `gh auth login` 完成认证后，我可以代为创建 Issue / PR。
2. 直接在 GitHub 网页新建 Issue，把上面正文与补丁文件贴入。
3. 如需 Pull Request：先 fork 仓库，将补丁应用到 `extension/` 对应文件后再提交。
