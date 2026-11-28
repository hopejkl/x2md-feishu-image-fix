# x2md 图片本地化补丁（飞书 + 公众号）

> 让 [x2md](https://github.com/izscc/x2md) 从飞书 / 微信公众号一键导出到 Obsidian 时，**图片也一起保存到本地 Vault**，不再留下需要登录态、断网即失效的远程链接；同时修复飞书长文档导出后**段落顺序串行**的问题。

本仓库保存的是对 x2md **浏览器扩展**四个 JS 文件的改动，已在本机 Windows + Chrome 环境实测通过。对应上游反馈：[izscc/x2md#7](https://github.com/izscc/x2md/issues/7)。

---

## 包含的三项改动

| 改动 | 涉及文件 | 说明 |
| --- | --- | --- |
| 飞书图片本地化 | `feishu.js`、`message_dispatcher.js`、`background_runtime.js` | 把正文中的飞书图片改写为 `![[X2MD/<哈希>.png]]`，用浏览器登录态下载 |
| 公众号图片本地化 | `wechat.js`、`message_dispatcher.js`、`background_runtime.js` | 微信 CDN 图片公开可访问，同样改写为本地 Obsidian 引用 |
| 飞书段落顺序修复 | `feishu.js` | 采集器原按 `data-block-id` 数字排序，文档编辑移动后会串行；改为按视觉位置排序 |

---

## 问题背景

x2md 能把飞书 / 公众号文章正文一键存成 Markdown 并写入 Obsidian Vault，但图片不行：

1. 飞书适配器 `extension/feishu.js`、公众号适配器 `extension/wechat.js` 输出的 `images` 数组都是空的，图片只以 `![](图片URL)` 写在正文里；
2. 保存流程 `app/core/save.ts` 只会下载 `images` 数组里的图片，**不会解析正文里的图片链接**；
3. 飞书图片流接口匿名访问返回 **401**，本地下载器 `safeDownload` 不带登录 Cookie；公众号图片虽然公开可访问，但同样没有进入下载流程；
4. 改 `download_images` 等配置也解决不了——没有可下载的项。

结果：Obsidian 中图片显示为 broken image，飞书图片断网后必然失效。

## 解决思路

在**浏览器扩展侧**补上这条链路——扩展运行在已登录的页面上下文里：

- `feishu.js` / `wechat.js`：捕获正文时把 `![](图片URL)` 改写为 Obsidian 本地引用 `![[X2MD/<哈希文件名>]]`，并通知后台下载；重复图片只下载一次；公众号图片按 `wx_fmt` 自动选 `.jpg/.png/.gif/.webp` 后缀；
- `message_dispatcher.js`：新增 `download_feishu_images`、`download_wechat_images` 两个消息动作；
- `background_runtime.js`：用 `chrome.downloads.download` 把图片存到下载目录下的 `X2MD/` 子目录；公众号域名白名单限制为 `mmbiz.qpic.cn` / `mmbiz.wpimg.cn`。

### 段落顺序修复

飞书滚动采集原按 `data-block-id` 的数字大小排序。文档经过编辑、移动后，块 ID 顺序与视觉顺序不一致，导致段落串行（例如"茉莉花"标题后接上本该在别处的内容）。现改为按块的文档坐标 `getBoundingClientRect().top + scrollTop` 排序，无论滚动到何处都稳定还原视觉顺序。

---

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `extension/feishu.js` | 飞书适配器（图片链接改写 + 触发下载 + 按视觉位置排序） |
| `extension/wechat.js` | 公众号适配器（微信图片链接改写 + 触发下载） |
| `extension/message_dispatcher.js` | 消息分发器（新增两个下载动作） |
| `extension/background_runtime.js` | 后台脚本（执行带浏览器会话的下载） |
| `patches/x2md-feishu-images.patch` | 四个文件相对原始版本的完整 unified diff |
| `patches/x2md-feishu-images-issue.md` | 提交给上游的 Issue 草稿全文 |

## 如何应用

### 方法一：直接替换文件（最简单）

1. 在安装 x2md 的目录下找到 `extension/`（例如 `D:\Users\bylip\Applications\X2MD\extension`）。
2. 先备份原始文件（建议加日期后缀）。
3. 用本仓库 `extension/` 下的四个同名文件覆盖。
4. 打开 `chrome://extensions` → 找到 X2MD 扩展 → 点击「重新加载」。
5. 刷新飞书 / 公众号页面，重新一键导出。

### 方法二：应用补丁

```bash
cd <x2md安装目录>
git apply /path/to/patches/x2md-feishu-images.patch
```

补丁路径基于 `extension/` 目录，请在仓库根目录执行。若只想要某一项改动，可从完整补丁中摘取对应文件的 diff 段落。

### 目录联接（必需）

让图片**真实存放在 Vault 的 `_attachments`**，而不是 C 盘。做法是把 junction 反向：`_attachments\X2MD` 为真实目录，`Downloads\X2MD` 指向它。Windows PowerShell：

```powershell
$vaultDir = "D:\obsidian vault\<你的Vault>\_attachments\X2MD"
$downloadDir = "C:\Users\<你>\Downloads\X2MD"

# 若已有旧联接，先安全删除（只删链接，不动目标）
if ((Get-Item -LiteralPath $vaultDir -Force).LinkType -eq 'Junction') {
  [System.IO.Directory]::Delete($vaultDir, $false)
}
if (Test-Path -LiteralPath $downloadDir) {
  Remove-Item -LiteralPath $downloadDir -Recurse -Force
}

New-Item -ItemType Directory -Path $vaultDir -Force | Out-Null
New-Item -ItemType Junction -Path $downloadDir -Target $vaultDir | Out-Null
```

这样扩展虽然写入下载目录，文件实体直接落在 Vault 的 `_attachments\X2MD` 下，Obsidian 无需任何中转即可索引。如果 Obsidian 的附件目录不是 `_attachments`，请改成本地实际配置值（可在 `.obsidian/app.json` 的 `attachmentFolderPath` 查看）。

---

## 验证结果（Windows + Chrome）

- 在已登录飞书的 Chrome 中导出含图飞书文档：图片落到 `_attachments\X2MD\`，Markdown 中写为 `![[X2MD/<哈希>.png]]`，Obsidian 中立即可见；
- 公众号文章图片（无需登录）同样落到 `_attachments\X2MD\`，按格式使用正确后缀；
- 长文档导出后段落顺序与原文视觉顺序一致，"茉莉花"等错位段落归位；
- 端到端验证：向 `Downloads\X2MD` 写入测试文件，文件真实出现在 Vault 目录下。

## 注意事项与局限

- 飞书图片需要 Chrome 中保持**飞书登录态**；未登录时图片流接口返回 401。公众号图片无需登录。
- x2md 升级可能覆盖这些文件；升级后请重新应用补丁。
- 本补丁只处理页面正文中 `https://` 远程图片；`blob:` / `data:` 形式的图片不受影响。公众号域名白名单仅限微信 CDN。
- 图片文件名按 URL 哈希生成，同一张图片不会重复下载。
- 目录联接是 Windows 特有的做法；macOS/Linux 可用符号链接（`ln -s`）替代。

---

*整理日期：2026-11-28 · 上游 Issue：https://github.com/izscc/x2md/issues/7*
