# x2md 飞书图片本地化补丁

> 让 [x2md](https://github.com/izscc/x2md) 从飞书一键导出到 Obsidian 时，**图片也一起保存到本地 Vault**，不再留下需要登录态、断网即失效的远程链接。

本仓库保存的是对 x2md **浏览器扩展**的三个 JS 文件的改动，已在本机 Windows + Chrome 环境实测通过。对应上游反馈：[izscc/x2md#7](https://github.com/izscc/x2md/issues/7)。

---

## 问题背景

x2md 能把飞书文档正文一键存成 Markdown 并写入 Obsidian Vault，但图片不行：

1. 飞书适配器 `extension/feishu.js` 输出的 `images` 数组是空的，图片只以 `![](飞书图片URL)` 写在正文里；
2. 保存流程 `app/core/save.ts` 只会下载 `images` 数组里的图片，**不会解析正文里的图片链接**；
3. 本地下载器 `safeDownload` 不带飞书登录 Cookie，而飞书图片流接口匿名访问返回 **401**；
4. 默认配置 `download_images: false`，且改配置也解决不了（没有可下载的项、也没有登录态）。

结果：Obsidian 中图片显示为 broken image，断网后必然失效。

## 解决思路

在**浏览器扩展侧**补上这条链路——因为扩展运行在已登录飞书的页面上下文里，天然带着登录态：

- `feishu.js`：捕获正文时把 `![](飞书图片URL)` 改写为 Obsidian 本地引用 `![[X2MD/<哈希>.png]]`，并通知后台下载；
- `message_dispatcher.js`：新增 `download_feishu_images` 消息动作；
- `background_runtime.js`：用 `chrome.downloads.download` 把图片存到 `Downloads/X2MD/<哈希>.png`。

再在 Obsidian 附件目录建一个目录联接（junction）：

```
D:\obsidian vault\<你的Vault>\_attachments\X2MD  →  C:\Users\<你>\Downloads\X2MD
```

这样 Obsidian 会直接索引下载目录里的图片，无需手动搬运。

---

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `extension/feishu.js` | 修改后的飞书适配器（改写图片链接 + 触发下载） |
| `extension/message_dispatcher.js` | 修改后的消息分发器（新增下载动作） |
| `extension/background_runtime.js` | 修改后的后台脚本（执行带登录态的下载） |
| `patches/x2md-feishu-images.patch` | 三个文件的 unified diff，可用 `git apply` 应用 |
| `patches/x2md-feishu-images-issue.md` | 提交给上游的 Issue 草稿全文 |

## 如何应用

### 方法一：直接替换文件（最简单）

1. 在安装 x2md 的目录下找到 `extension/`（例如 `D:\Users\bylip\Applications\X2MD\extension`）。
2. 先备份原始的三个文件。
3. 用本仓库 `extension/` 下的三个同名文件覆盖。
4. 打开 `chrome://extensions` → 找到 X2MD 扩展 → 点击「重新加载」。
5. 刷新飞书文档页面，重新一键导出。

### 方法二：应用补丁

```bash
cd <x2md安装目录>
git apply /path/to/patches/x2md-feishu-images.patch
```

补丁路径基于 `extension/` 目录，请在仓库根目录执行。

### 目录联接（必需）

在 Obsidian Vault 的 `_attachments` 下创建指向下载目录的联接。Windows PowerShell：

```powershell
New-Item -ItemType Junction `
  -Path "D:\obsidian vault\<你的Vault>\_attachments\X2MD" `
  -Target "C:\Users\<你>\Downloads\X2MD"
```

如果 Obsidian 的附件目录不是 `_attachments`，请改成本地实际配置值（可在 `.obsidian/app.json` 的 `attachmentFolderPath` 查看）。

---

## 验证结果（Windows + Chrome）

- 在已登录飞书的 Chrome 中打开一篇含 3 张图片的飞书文档，一键导出；
- 图片自动下载到 `Downloads\X2MD\<哈希>.png`；
- Markdown 中写为 `![[X2MD/<哈希>.png]]`；
- Obsidian 中立即可见，无需手动修复。

## 注意事项与局限

- 需要 Chrome 中保持**飞书登录态**；未登录时图片流接口返回 401。
- x2md 升级可能覆盖这三个文件；升级后请重新应用补丁（备份文件命名建议加日期）。
- 本补丁只处理 `*.feishu.cn` 下 `/wiki/`、`/docx/` 页面的远程图片；`blob:` / `data:` 形式的图片不受影响。
- 图片文件名是按 URL 哈希生成的，同一张图片不会重复下载。
- 目录联接是 Windows 特有的做法；macOS/Linux 可用符号链接（`ln -s`）替代。

---

*整理日期：2026-11-28 · 上游 Issue：https://github.com/izscc/x2md/issues/7*
