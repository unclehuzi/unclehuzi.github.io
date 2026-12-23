# 重启图床


RT

<!--more-->

有些论坛的写作环境确实支持markdown，但需要额外手动上传图片，遂还是延续GitHub图床的方式来解决吧

以前还要各种百度搜教程，现如今直接问AI了，教我各种配置，在此也一并记录下吧

我的需求是通过obsidian、trae写作时能直接将图片上传图床。以下是chatgpt给的方案

---

我们这次按实际操作一步一步完成，每个阶段先验证成功，再进入下一阶段。最终目标是两个编辑器都能自动上传图片，并且生成 jsDelivr CDN 链接。

我核实了你现有的 GitHub 仓库，发现一个需要注意的地方：你的 `master` 分支已经有 `images/` 和 `img/` 两个目录，还有一些历史图片保存在根目录。我们不必重构仓库，**新上传的图片统一进入 **`images/`**，原来的目录和文件全部保留。**


# **一、最终配置方案**

**统一图片上传系统**

![image](统一图片上传系统.png)

最终生成的 Markdown 类似：

```markdown
![image](https://cdn.jsdelivr.net/gh/unclehuzi/pic@master/images/2026/xxx.png)
```

整个配置分成六个阶段：

| 阶段 | 工作内容                  | 验收标准               |
| -- | --------------------- | ------------------ |
| M1 | Node.js、PicGo-Core 安装 | 命令行正常运行            |
| M2 | GitHub Token、图床配置     | 图片成功上传             |
| M3 | jsDelivr、代理自动切换       | 代理开关都能适配           |
| M4 | Obsidian 接入           | 粘贴图片自动上传           |
| M5 | Trae 接入               | Markdown 粘贴图片自动上传  |
| M6 | 其他文件上传                | PDF、Word 等附件也有统一入口 |

注意：M4 和 M5 的自动粘贴功能主要针对图片；其他附件我们在 M6 单独设计，不把图片插件当成通用附件管理工具。

# **二、M1：检查 Mac 环境**

先从基础环境开始。

目前 PicGo-Core 最新的 3.1.0 版本要求 Node.js `>=20.19.0` 或 `>=22.12.0`。我建议使用 Node.js 22 LTS，兼容性比较稳妥。

[image](https://www.google.com/s2/favicons?domain=https://www.npmjs.com\&sz=32)

npm



在你的 Mac 终端中执行：

```bash
echo "========== 系统架构 =========="
uname -m

echo "========== Node.js =========="
node -v

echo "========== npm =========="
npm -v

echo "========== Node 路径 =========="
which node

echo "========== npm 路径 =========="
which npm

echo "========== PicGo =========="
which picgo
```

**预期结果**

| 检查项     | 预期                 |
| ------- | ------------------ |
| Mac 架构  | `x86_64`           |
| Node.js | `v22.12.0` 或更高兼容版本 |
| npm     | 能正常输出版本            |
| Node 路径 | 有效文件路径             |
| PicGo   | 可能尚未安装             |

你使用的是 Intel Mac，因此这里预期是 x86_64。

如果 Node.js 已经满足版本要求，就不需要重新安装。

如果版本不满足，我会根据你当前的安装方式确定升级方案，不建议盲目覆盖现有 Node 环境。

# **三、后续配置的具体内容**

先把完整流程给你，避免我们在配置过程中改变架构。

**M2：GitHub 授权和 PicGo 配置**

我们会创建一个 Fine-grained Token：

[创建 GitHub Token](https://github.com/settings/personal-access-tokens/new?utm_source=chatgpt.com)

权限只开放：

- 仓库：`unclehuzi/pic`
- Contents：Read and write
- Metadata：Read-only

GitHub 官方文件上传 API 要求 Fine-grained Token 具有 Contents: write 权限。

[image](https://www.google.com/s2/favicons?domain=https://docs.github.com\&sz=32)

GitHub Docs+1



PicGo 配置为：

| 参数          | 值                                                  |
| ----------- | -------------------------------------------------- |
| Uploader    | github                                             |
| Config Name | GitHub-Images                                      |
| repo        | unclehuzi/pic                                      |
| branch      | master                                             |
| path        | images/                                            |
| customUrl   | `https://cdn.jsdelivr.net/gh/unclehuzi/pic@master` |


**配置结果：**

picgo upload "$HOME/Desktop/picgo-test.png" \
  --uploader github \
  --configName GitHub-Images
[PicGo INFO]: Before transform
[PicGo INFO]: Transforming... Current transformer is [path]
[PicGo INFO]: Before upload
[PicGo INFO]: Uploading... Current uploader is [github]
[PicGo SUCCESS]:
https://cdn.jsdelivr.net/gh/unclehuzi/pic@master/images/picgo-test.png

**M3：动态代理**

**因为关闭了代理也正常运行，所以暂时跳过了 M3 配置。直接让 Obsidian 和 Trae 调用同一个 PicGo-Core 即可**

我们创建一个本地脚本：

```plaintext
~/.picgo/bin/picgo-smart
```

其工作逻辑为：

```plaintext
编辑器调用上传
       |
       v
检测 127.0.0.1:7897 代理是否可用
       |
       +---- 可用且 GitHub API 可达
       |            |
       |            v
       |         使用代理上传
       |
       +---- 不可用
                    |
                    v
                 尝试直连
```

不是单纯检查端口是否开启，而是实际测试代理访问 GitHub API 的能力。

PicGo-Core 官方 CLI 支持 `--proxy` 参数，可以让这个逻辑实现。

[image](https://www.google.com/s2/favicons?domain=https://docs.picgo.app\&sz=32)

PicGo Docs+1



**M4：Obsidian**

使用 [Image auto upload](https://github.com/renmu123/obsidian-image-auto-upload-plugin?utm_source=chatgpt.com) 插件，选择 PicGo-Core 模式。

最新 Release 为 4.1.0。其中文文档明确支持设置 PicGo-Core 可执行文件路径，但也注明 macOS 未经过测试，所以我们会先用临时 Vault 验证，再接入你的正式 Vault。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



由于你之前遇到社区插件市场加载问题，我们优先准备 GitHub Release 手动安装方案。

M3 已通过：代理关闭时也能成功上传

这次测试非常关键。现在已经确认：

- GitHub API 可以直连。
- GitHub API 也可以通过代理访问。
- PicGo-Core 在关闭代理软件后仍然可以上传。
- jsDelivr 链接生成正常。

**因此，我们决定简化架构：暂时不安装智能代理脚本，也不配置 PicGo 代理。**

直接让 Obsidian 和 Trae 调用同一个 PicGo-Core 即可。以后换到无法直连 GitHub 的网络，再增加代理适配，不必现在引入额外复杂度。

目前你的核心上传链路已经完成：

**统一上传引擎**

正常

Node.js 26.15.1 · PicGo-Core 3.3.4

GitHub 上传

正常

代理关闭直连

正常

jsDelivr CDN

正常

# **M4：接入 Obsidian**

我核实了插件源码，有一个对我们配置很重要的细节：

**Image auto upload 调用 PicGo-Core 时，执行的是&#x20;**`picgo upload`**，默认不会自动附带&#x20;**`--configName GitHub-Images`**。**

所以必须确保 GitHub-Images 是 PicGo-Core 当前默认配置。另外，你的 Node.js 是通过 nvm 安装的，从 macOS Dock 启动 Obsidian 时，可能无法继承终端里的 nvm PATH。我们先解决这两个问题。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **4.1 设置 PicGo 默认图床**

终端执行：

```bash
picgo use uploader github GitHub-Images
```

这是 PicGo-Core 官方支持的配置切换命令。

[image](https://www.google.com/s2/favicons?domain=https://picgo.github.io\&sz=32)

PicGo Docs+1



## **4.2 创建统一启动脚本**

以后 Obsidian 和 Trae 都调用这个脚本，避免找不到 nvm 中的 Node.js。

复制执行：

```bash
mkdir -p "$HOME/.picgo/bin"

cat > "$HOME/.picgo/bin/picgo-launcher" <<'EOF'
#!/bin/zsh

export PATH="$HOME/.nvm/versions/node/v26.15.1/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"

exec "$HOME/.nvm/versions/node/v26.15.1/bin/picgo" "$@"
EOF

chmod 700 "$HOME/.picgo/bin/picgo-launcher"
```

验证：

```bash
"$HOME/.picgo/bin/picgo-launcher" -v
```

应该返回：

```plaintext
3.3.4
```

再测试一次不指定配置名称的上传，模拟 Obsidian 插件的实际调用方式：

```bash
TEST="$HOME/Desktop/picgo-launcher-test-$(date +%Y%m%d%H%M%S).png"

cp "$HOME/Desktop/picgo-test.png" "$TEST"

"$HOME/.picgo/bin/picgo-launcher" upload "$TEST"
```

应该成功返回 jsDelivr 地址。



验收点

&#x20;这次测试成功，说明 Obsidian 可以通过统一启动脚本调用正确的 PicGo-Core 和默认图床。



## **4.3 安装 Obsidian 插件**

使用官方插件：

[Image auto upload 4.1.0 Release](https://github.com/renmu123/obsidian-image-auto-upload-plugin/releases?utm_source=chatgpt.com)

我核实到目前最新发布版本是 4.1.0，发布日期为 2024 年 11 月 28 日。插件支持 PicGo-Core，但作者注明未经 macOS 测试，因此我们会先小范围验证。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



由于你之前社区插件市场无法加载，这次采用手动安装。

操作：

1. 打开 Release 页面。
2. 找到 4.1.0 的 Assets。
3. 下载插件发布文件中的 `main.js`、`manifest.json` 和存在的 `styles.css`。
4. 在 Obsidian 当前 Vault 中创建目录：

```plaintext
你的Vault/
└── .obsidian/
    └── plugins/
        └── obsidian-image-auto-upload-plugin/
```

5. 将下载的文件放进去。
6. 完全退出 Obsidian（Command + Q），重新启动。

注意：不要把 GitHub 源码 ZIP 直接当成插件安装包。

## **4.4 配置 Obsidian**

进入：

`设置 → 第三方插件 → 已安装插件 → Image auto upload`

配置如下：

## **Obsidian 插件配置**

**Default uploader**

PicGo-Core

**PicGo-Core path**

```plaintext
/Users/huwei/.picgo/bin/picgo-launcher
```

| 其他配置                            | 设置           |
| ------------------------------- | ------------ |
| Auto pasted upload              | 开启           |
| Remote server mode              | 关闭           |
| Work on network                 | 关闭           |
| Delete source file after upload | 关闭           |
| Image desc                      | origin（默认即可） |

这里的配置名称和路径字段来自插件实际设置源码。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



特别注意：不要配置 `http://127.0.0.1:36677/upload`。这是 PicGo 桌面版 Server 模式使用的地址，我们采用的是直接调用 PicGo-Core，不需要启动 Server。

## **4.5 测试自动上传**

先在 Obsidian 新建一篇临时笔记：

`PicGo 图床测试.md`

然后：

1. 用 macOS 截图快捷键截取一小块屏幕。
2. 在 Obsidian 编辑区按 `Command + V`。
3. 等待图片上传。
4. 检查笔记中的 Markdown。

成功后应类似：

```markdown
![截图名称](https://cdn.jsdelivr.net/gh/unclehuzi/pic@master/images/xxxx.png)
```

同时检查 GitHub：

[检查图片是否上传到 GitHub](https://github.com/unclehuzi/pic/tree/master/images?utm_source=chatgpt.com)

## **M4 验收后，再进入 Trae**

Trae 我们准备使用 [PicGo Paste 扩展](https://marketplace.visualstudio.com/items?itemName=zcyisiee.vscode-picgo-paste\&utm_source=chatgpt.com)。

它支持 macOS 的 Cmd+V 图片粘贴上传，也支持自定义 PicGo CLI 路径。

[image](https://www.google.com/s2/favicons?domain=https://marketplace.visualstudio.com\&sz=32)

Visual Studio Marketplace



届时直接复用：

```plaintext
/Users/huwei/.picgo/bin/picgo-launcher
```

不需要再配置 Token、图床、CDN 或 Node.js。

**你现在先完成 4.1～4.5。** 尤其把启动脚本的两次测试结果，以及 Obsidian 粘贴图片的结果告诉我。假如 Obsidian 仍然失败，请把开发者工具 Console 的错误发来，我们针对 macOS 子进程调用排查，不动已经成功的 GitHub 图床配置。

**M5：Trae**

使用 [PicGo Paste](https://marketplace.visualstudio.com/items?itemName=zcyisiee.vscode-picgo-paste\&utm_source=chatgpt.com) 扩展。

它支持 macOS、Markdown 图片粘贴、PicGo 路径自定义。Trae 官方支持从 VS Code Marketplace 获取扩展，以及通过 VSIX 手动安装。

[image](https://www.google.com/s2/favicons?domain=https://marketplace.visualstudio.com\&sz=32)

Visual Studio Marketplace+1


![image](https://cdn.jsdelivr.net/gh/unclehuzi/pic@master/images/vscode_picgo_1797998370441.png)


**M6：其他附件**

图片的问题解决了，满足需求了，暂时没继续处理了。

给 PDF、Word、ZIP 等建立统一上传入口，将它们放到独立的 `files/` 目录，避免图片和文档混在一起。



# **四、现在请先完成 M1**

**M1 环境检查结果**

执行上面的命令，将结果填入这里。也可以直接复制整个终端输出发给我。

Node.js 版本

npm 版本

Node.js 路径

PicGo 是否已安装及其路径

提交环境信息，继续 M1

**安全提醒：** 后续创建 GitHub Token 时，只在你的 Mac 本地填写。不要把 Token、`~/.picgo/config.json` 的完整内容或包含 Token 的截图发到聊天里。

我们先把 PicGo-Core 安装和 GitHub 上传测试跑通，再接入两个编辑器。这样每一步都有明确的成功标准，不会出现两个插件装好了却都无法上传的情况。




---

=== buy me a coffe :) ===


![buy me a coffe :)](https://unclehuzi.github.io/about/wechatPay.jpg#center)

--- 




<head> 
    <script defer src="https://use.fontawesome.com/releases/v5.0.13/js/all.js"></script> 
    <script defer src="https://use.fontawesome.com/releases/v5.0.13/js/v4-shims.js"></script> 
</head> 
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.0.13/css/all.css">
