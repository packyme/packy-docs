---
title: Antigravity配置
icon: vscode-icons:file-type-gemini
order: 7
---

CC Switch 把 Antigravity 当作独立应用来管。本教程只用 **直连**：选中 PackyCode 后，它会把网关和模型写进 Antigravity 桌面端与 `agy` 共用的 `config.json`。不用自己设环境变量。

文件位置是 `%USERPROFILE%\.gemini\config\config.json`（macOS / Linux 为 `~/.gemini/config/config.json`）。写入的字段和手改文件的示例见 [Antigravity配置](/docs/cli/9-antigravity.html)。

::: warning 不要泄露 API 令牌
示例不出现真实令牌。请在 PackyAPI 弹窗里复制后粘贴，不要把令牌截进截图、聊天记录、公开仓库或工单。
:::

1. 打开 CC Switch，在左侧栏选择 **Antigravity**。页面上方停在 **直连**。点「路由」或「聚合」只是查看，本教程不要切过去。

![](/assets/image/CC-Switch/guide/v4/agy-provider.webp)

2. 点击右上角 **添加供应商**。在搜索框输入 `packycode`，在「第三方平台」分类里选择 **PackyCode**。

3. 按 [创建 API 令牌](/docs/register/4-token.html) 创建令牌。本页示例对应的分组是 **gemini**（模型广场显示为 gemini 普通渠道），模型 ID 是 `gemini-4-carbon`、`gemini-4-hydrogen`、`gemini-4-neon`。提交后在弹窗里复制完整密钥。

![](/assets/image/QuickStart/010.webp)

4. 在添加或编辑表单里按下面填写。已经加过 PackyCode 时，点卡片上的铅笔进入同一张表单。

![](/assets/image/CC-Switch/guide/v4/agy-edit.webp)

- **官网链接**：保持 `https://www.packyapi.ai`。这是供应商主页，卡片上也会显示它，不能当成请求地址。
- **API Key**：粘贴刚复制的令牌。输入框会把内容显示成圆点。
- **请求地址**：改成 `https://cf.api.fan`。不要加 `/v1` 或 `/v1beta`。延迟敏感时可以改成 `https://slb-v1.api.fan`。
- **协议**：选 **Gemini 原生 (genai)**。
- **模型 ID**：点 **+ 手动添加**。预设如果带了别的模型 ID，删掉，改成下面三行，并把 `gemini-4-carbon` 标成 **默认**。

| 模型 ID | 上下文窗口 | 输出上限 | 支持图片 | 思考档位 |
| --- | --- | --- | --- | --- |
| `gemini-4-carbon` | `1048576` | `32768` | 开 | low、medium、high |
| `gemini-4-hydrogen` | `1048576` | `65536` | 开 | low、medium、high、xhigh |
| `gemini-4-neon` | `1048576` | `65536` | 开 | low、medium、high、xhigh |

每个模型行左边的箭头，以及下面的 **高级选项**，用来填上下文窗口、输出上限、图片和思考档位。上下文窗口至少是输出上限的 2 倍；只填输出上限时，`agy` 会报错。

表单底部的 **配置文件（config.json）** 只是预览。`gateway`、`models`、`caCertPath` 由上面的选项决定，在预览里改了不会保存。预览里其余内容是 `agy` 的全局设置，保存后对所有供应商卡生效，桌面版要重启才读到。

填完点击右下角 **添加**。

::: warning 卡片上的网址不是请求地址
PackyCode 卡片下面显示的 `https://www.packyapi.ai` 是供应商主页。真正发出请求的地址是表单里的请求地址。`https://www.packyapi.ai` 是控制台网页，不能当接口地址。
:::

::: important 模型 ID 必须属于当前令牌的分组
令牌不在 **gemini** 分组时，不要沿用上表的三个 ID。改成 [模型广场](/docs/token/1-intro.html) 里该分组实际列出的 ID，并同步改默认模型。上下文和输出上限按模型广场的标注调整。
:::

5. 回到供应商列表。PackyCode 卡片如果还不是 **使用中**，点卡片上的 **切换**。顶部应是「直连 · PackyCode」。

切换时 CC Switch 只改 `config.json` 里的 `gateway` 和 `models`。`plugins`、`sidecars`、`userSettings` 会保留。协议是 Gemini 原生：`wireProtocol` 为 `genai`，`apiKey` 和请求头 `x-goog-api-key` 是同一个令牌。

6. 已经开着的 `agy` 和 Antigravity 桌面版不会热更新。把它们退出后重新打开。新开一个终端执行：

```bash
agy models
```

输出里能看到上面三个模型 ID，即表示这份配置已经被读到。再发一句测试，能收到回复即表示配置成功。

## 和手改配置文件的关系

两种方式写的是同一个文件。已经用 [配置文件教程](/docs/cli/9-antigravity.html) 改过的，不必再在 CC Switch 里建一张重复的卡。反过来，用 CC Switch 切换之后，也不要再手动把 `gateway` 整段删掉。
