---
title: Antigravity配置
icon: vscode-icons:file-type-gemini
order: 9
---

Antigravity 桌面端和命令行 `agy` 读的是同一份配置文件。Windows 路径是 `%USERPROFILE%\.gemini\config\config.json`，macOS / Linux 是 `~/.gemini/config/config.json`。把网关和模型写进这个文件，即可通过 PackyAPI 使用 Gemini 模型。

本教程只改配置文件，不使用环境变量。

::: warning 不要泄露 API 令牌
下面示例里的 `xxx` 只是占位符。请换成你在 PackyAPI 创建的令牌。不要在截图、聊天记录、公开仓库或工单里展示真实令牌，也不要把含令牌的 `config.json` 提交到 Git 仓库。
:::

也可以用 CC Switch 写入同一份文件，见 [Antigravity（CC Switch）](/docs/ccswitch/7-antigravity.html)。两种方式不要各写一套互相覆盖。

## 安装

桌面端从 [Antigravity 下载页](https://antigravity.google/download) 安装。命令行用官方脚本安装，不经过 npm，也不依赖 Node.js。只用 Antigravity 时可以跳过 [环境确认（Node.js 与 npm）](/docs/cli/1-env.html)。

::: tabs

@tab Windows

打开 PowerShell，执行：

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

@tab macOS / Linux

打开终端，执行：

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

:::

安装脚本会把 `agy` 放到用户目录（Windows 为 `%LOCALAPPDATA%\agy\bin`）。装完后**重新打开一个终端**，再确认版本：

```bash
agy --version
```

当前终端如果是在安装前打开的，会提示找不到 `agy`。关掉这个窗口，新开一个再执行即可。

## 准备令牌

1. 在 [模型广场](/docs/token/1-intro.html) 查看要用的模型 ID，以及它属于哪个令牌分组。
2. 按 [创建 API 令牌](/docs/register/4-token.html) 创建令牌。本页示例对应的分组是 **gemini**（模型广场显示为 gemini 普通渠道），模型 ID 为 `gemini-4-carbon`、`gemini-4-hydrogen`、`gemini-4-neon`。
3. 令牌提交后只显示一次，在弹窗里复制完整密钥。

![](/assets/image/QuickStart/010.webp)

::: important 模型 ID 必须属于当前令牌的分组
分组选错时，请求会报模型不存在。如果你的令牌不在 **gemini** 分组，不要沿用下面的三个模型 ID，改成模型广场里该分组实际列出的 ID，并同步修改 `defaultModelId`。
:::

## 打开配置文件

::: tabs

@tab Windows

键盘按下 “Win+R”，输入下面的路径后回车：

```text
%USERPROFILE%\.gemini\config
```

@tab macOS / Linux

配置文件路径为：

```text
~/.gemini/config/config.json
```

目录不存在时先创建：

```bash
mkdir -p ~/.gemini/config
```

:::

这个目录里的 `config.json` 就是桌面端和 `agy` 共用的配置。还没有这个文件时，新建一个同名文件。

![](/assets/image/Antigravity/01-folder.webp)

> [!important]
> 文件里如果已经有 `plugins`、`sidecars`、`userSettings` 等字段，保留它们。只合并下面的 `gateway` 和 `models`，不要把整个文件删掉重写。

## 写入网关和模型

把下面两段合并进 `config.json`。`apiKey` 和 `customHeaders` 里的 `x-goog-api-key` 填**同一个** PackyAPI 令牌，两处都把 `xxx` 换成它。

```json
{
  "gateway": {
    "apiKey": "xxx",
    "customHeaders": {
      "x-goog-api-key": "xxx"
    },
    "enabled": true,
    "url": "https://cf.api.fan",
    "wireProtocol": "genai"
  },
  "models": {
    "defaultModelId": "gemini-4-carbon",
    "list": [
      {
        "maxOutputTokens": 32768,
        "maxTokens": 1048576,
        "modelId": "gemini-4-carbon",
        "supportsImages": true
      },
      {
        "maxOutputTokens": 65536,
        "maxTokens": 1048576,
        "modelId": "gemini-4-hydrogen",
        "supportsImages": true
      },
      {
        "maxOutputTokens": 65536,
        "maxTokens": 1048576,
        "modelId": "gemini-4-neon",
        "supportsImages": true
      }
    ]
  }
}
```

![](/assets/image/Antigravity/02-config.webp)

字段按上面的写法保留：

- `url` 填根地址，不要加 `/v1` 或 `/v1beta`。示例用的是全球端点 `https://cf.api.fan`。延迟敏感时可以改成优化端点 `https://slb-v1.api.fan`。`https://www.packyapi.ai` 是控制台网页，不能填在这里。
- `wireProtocol` 保持 `genai`。这里的 Gemini 模型走 Gemini 原生协议，不是 OpenAI 协议。
- `enabled` 保持 `true`。
- `defaultModelId` 必须是 `models.list` 里的某一个 `modelId`。
- `maxTokens` 是上下文长度，`maxOutputTokens` 是单次输出上限。示例里的数字与当前这组模型一致：`gemini-4-carbon` 的输出上限是 `32768`，另外两个是 `65536`。换成别的模型时，按模型广场标注调整。

密钥和地址都写在这份 `config.json` 里。不要改用环境变量，也不要写到 `~/.gemini/antigravity-cli/settings.json`。那个文件管不了这里的网关。

## 验证

保存文件后，重新打开一个终端，执行：

```bash
agy models
```

输出里能看到配置中的模型 ID，就说明这份文件已经被读到。默认模型是 `gemini-4-carbon`。

![](/assets/image/Antigravity/03-models.webp)

然后进入项目目录，执行 `agy`，发一句测试。能正常回复即表示配置成功。桌面端读的是同一个文件，改完后重新打开 Antigravity。

## 常见问题

1. 提示模型不存在：令牌分组和 `modelId` 不一致。回到模型广场，换成该分组里实际存在的 ID。
2. 请求地址不要带 `/v1` 或 `/v1beta`，`wireProtocol` 保持 `genai`。
3. `apiKey` 和 `x-goog-api-key` 都要填，而且是同一个令牌。
4. `gateway.enabled` 必须是 `true`。
5. 新终端里仍然找不到 `agy`：确认安装目录 `%LOCALAPPDATA%\agy\bin`（macOS / Linux 为 `~/.local/bin`）已在 PATH 中，然后再次打开终端。

安装步骤的上游说明见 [Antigravity CLI 安装文档](https://antigravity.google/docs/cli/install)。
