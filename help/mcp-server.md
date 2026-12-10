---
title: Marketo Engage MCP 服务器
description: 了解如何将AI助手连接到Marketo Engage MCP服务器并配置客户端凭据。
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2548'
ht-degree: 1%
---

# [!DNL Marketo Engage] MCP服务器

模型上下文协议(Model Context Protocol， MCP)是一种将AI工具连接到外部服务的开放标准。 [!DNL Marketo Engage] MCP服务器将您的AI助手连接到[!DNL Marketo]。 使用此页可以配置和验证连接。 有关工具发现、可用性要求和营销提示示例，请参阅[MCP操作和提示示例](mcp-server-operations.md)。

当您的AI工具调用MCP服务器时，服务器使用该请求中的凭据执行相应的REST API调用。 您无需安装、部署或运行服务器端软件。

>[!IMPORTANT]
>
>模型上下文协议(Model Context Protocol，MCP)是一种新兴的开源标准，它存在安全或可靠性风险。 Adobe MCP服务器集成和相关文档按“原样”提供，不提供任何类型的担保。
>将MCP客户端或服务器连接到Adobe产品是客户选择的配置，客户负责评估任何MCP集成的安全性和适用性。 Adobe对于因错误配置、滥用MCP、第三方实施中的漏洞或通过支持MCP的工作流执行的意外操作而产生的问题，概不负责。
>为了降低风险，Adobe鼓励您在生产使用之前在沙盒环境中测试集成，并在确认或依赖集成之前，仔细审查和验证所有MCP启动的操作和响应。

## 用例

要查找角色的提示，请参阅[按角色提示示例](mcp-server-operations.md#prompt-examples)。

服务器提供对[!DNL Marketo]数据和操作的访问权限。 AI助手使用返回的数据来分析结果或协调工作流。 示例包括：

| 角色 | 目标 | 工作流示例 |
| ---- | ---- | ---------------- |
| 营销用户 | 了解实例 | 检查项目、文件夹、渠道和商机的记录活动。 |
| 营销用户 | 分析性能 | 比较已定义报告时间范围内的电子邮件参与情况，并准备可下载的报告。 |
| 营销用户 | 准备营销资产 | 创建项目、构建受众或准备注册表单以供审阅。 |
| 管理员 | 管理共享资源 | 在更改项目标记、区域项目副本和多个营销活动使用的智能列表之前，请对其进行审核。 |
| Developer | 更新营销活动配置 | 检查智能列表规则或营销活动流设置，并应用已批准的更改。 |
| 管理员或开发人员 | 跨系统合并数据 | 将营销活动与CRM结果进行比较，或为已批准的[!DNL Slack]目标准备潜在客户摘要。 |

CRM访问、[!DNL Slack]消息传递和文件生成需要在AI助手中拥有单独的工具和权限。 它们不是[!DNL Marketo] MCP服务器提供的功能。 在尝试工作流之前发现可用的工具，并在批准更改和数据共享目标之前对其进行审核。

## [!DNL Marketo Engage] MCP执行和不执行的操作

了解MCP的范围有助于在连接AI工具之前设定期望值。

**MCP可以：**

* 通过标准REST API提供对[!DNL Marketo]数据和功能的访问
* 使用您在每个请求中提供的凭据代表您执行API调用
* 支持多个同步用户，每个用户均使用自己的凭据进行连接
* 自动处理OAuth令牌刷新。 您不需要管理令牌过期
* 在租户隔离的环境中操作，因此您的数据绝不会与其他用户的会话相交

**MCP不是：**

* 使用、托管或运行任何AI或机器学习模型。 AI工具执行所有AI处理，而不是MCP
* 对任何数据进行培训或从中学习，包括您的客户数据
* 生成预测、建议或决策。 决策是下游人工智能工具或用户的责任
* 在请求之间存储或保留凭据、请求数据或会话状态
* 要求您安装、部署或管理任何服务器端软件

MCP请求和响应可以包括潜在客户级别的数据和个人信息。 仅请求任务所需的字段，并在导出数据或与其他服务共享数据之前按照贵组织的策略操作。

## 先决条件

* 启用了REST API访问权限的[!DNL Marketo]实例
* 为您的Munchkin帐户ID启用了MCP访问
* 在[!DNL Marketo] LaunchPoint中创建API凭据的管理员访问权限
* 一个与MCP兼容的AI客户端，它支持可流式处理的HTTP和自定义请求标头
* 对MCP服务器URL的网络访问： `https://marketo-mcp.adobe.io/mcp`

## 获取Marketo凭据

您需要[!DNL Marketo]实例中的以下值：

* **客户端ID**
* **客户端密码**
* **Munchkin帐户ID**

如果您已经拥有这些工具，请跳到[配置您的AI工具](#configure-your-ai-tool)。

### 客户端ID和客户端密码

1. 转到&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**。
1. Select您的API服务。 如果没有服务类型，请选择&#x200B;**[!UICONTROL New]** > **[!UICONTROL New Service]**，选择&#x200B;**[!UICONTROL Custom]**&#x200B;作为服务类型，并分配一个专用的API用户。
1. Select **[!UICONTROL View Details]**&#x200B;并复制&#x200B;**[!UICONTROL Client ID]**&#x200B;和&#x200B;**[!UICONTROL Client Secret]**&#x200B;值。

### Munchkin帐户ID

1. 转到&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**。
1. 复制&#x200B;**[!UICONTROL Munchkin Account ID]**。 格式为`XXX-XXX-XXX`，与实例URL的前缀匹配。

## 配置AI工具

根据工具的不同，配置会略有不同。 本节提供常用工具的连接示例。

>[!TIP]
>
>若要连接到多个[!DNL Marketo]实例，请在MCP配置中添加具有唯一名称的单独条目： `marketo-prod`和`marketo-staging`，每个条目都具有相应的凭据。

>[!BEGINTABS]

>[!TAB 克劳德桌面]

### 克劳德桌面/Web {#claude-desktop}

Claude直接连接到托管的MCP服务器。 您无需安装Node.js、下载网桥或编辑`claude_desktop_config.json`。

1. 转到&#x200B;**[!UICONTROL Customize]** > **[!UICONTROL Connectors]**。
1. Select **[!UICONTROL Add]** > **[!UICONTROL Add custom connector]**。
1. 输入`https://marketo-mcp.adobe.io/mcp`，然后选择&#x200B;**[!UICONTROL Continue]**。
1. 输入连接器名称，并选择&#x200B;**[!UICONTROL No sign-in]**&#x200B;作为登录方法。
1. 在&#x200B;**[!UICONTROL Other options]**&#x200B;下，选择&#x200B;**[!UICONTROL Add extra header]**，滚动到“自定义标头……”，然后添加每个所需的标头：

   | 标头 | 值 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | 您的客户端ID |
   | `X-Marketo-Client-Secret` | 您的客户端密码 |
   | `X-Marketo-Munchkin-Id` | 您的Munchkin帐户ID |

1. 选择 **[!UICONTROL Add]**。

对于团队和企业计划，所有者或授权管理员必须在&#x200B;**[!UICONTROL Organization settings]** > **[!UICONTROL Connectors]**&#x200B;下添加连接器，成员才能连接到该连接器。 如果Claude不批准自定义标题名称，请联系慈善支持以请求批准。

添加连接器后，从聊天编辑器中为要使用该连接器的每个对话启用它。 请参阅[Claude的远程MCP连接器帮助](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}。

>[!TAB 游标]

### 光标 {#cursor}

在`~/.cursor/mcp.json`中的`mcpServers`下为您的用户帐户添加`marketo`条目，或在您的项目目录中添加`.cursor/mcp.json`。 保留所有现有服务器并将凭据占位符替换为您的值：

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

确认已在客户端的MCP设置中打开服务器。 查看[Cursor的MCP帮助](https://docs.grok.com/build/agents-window/mcp){target="_blank"}。

>[!TAB 克劳德代码CLI]

### 克劳德代码(CLI) {#claude-code}

在终端中运行以下命令，替换您的凭据：

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

该命令会为当前项目添加服务器和您的用户帐户。 要使其在项目间可用，请添加`--scope user`。 要检查克劳德代码中的连接，请运行`/mcp`。 查看[克劳德代码的MCP帮助](https://code.claude.com/docs/en/mcp){target="_blank"}。

该命令将提供的标头值存储在客户端配置中。

>[!TAB OpenAI代码]

### OpenAI代码 {#codex}

将以下内容添加到`~/.codex/config.toml`，并保留任何现有配置：

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

在运行代码库的进程环境中设置`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`和`MARKETO_MUNCHKIN_ID`。 `env_http_headers`中的值是环境变量名称，而不是凭据。

启动新的Codex会话并运行`/mcp`以检查连接。 请参阅[OpenAI的代码MCP帮助](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}。

>[!TAB Gemini CLI]

### Gemini CLI

要将[!DNL Marketo Engage] MCP服务器添加到您的用户配置中，请在外壳环境中设置`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`和`MARKETO_MUNCHKIN_ID`。 然后运行以下命令：

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

保存的标题值是凭据，而不是环境变量引用。 保护配置文件，不要将其提交到版本控制。

若要改为将服务器添加到一个项目，请省略`-s user`并从项目目录运行该命令。 若要手动配置服务器，请在`.gemini/settings.json`或`~/.gemini/settings.json`中的`mcpServers`下添加相同的服务器和标头值。

重新启动会话并运行`/mcp`以检查连接。 请参阅[Gemini CLI的MCP帮助](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}。

>[!TAB 使用GitHub Copilot的 VS代码]

### 使用GitHub Copilot的VS代码 {#vscode}

使用引导式设置将服务器添加到Copilot：

1. 在Copilot聊天会话中，选择Copilot界面。
1. 运行&#x200B;**[!UICONTROL Chat: Open Customizations]**，然后选择&#x200B;**[!UICONTROL MCP Servers]** > **[!UICONTROL Add Server]**。
1. 输入服务器名称和`https://marketo-mcp.adobe.io/mcp`。
1. Select **[!UICONTROL HTTP]**，然后选择&#x200B;**[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**。
1. 添加三个必需的标头：

   | 标头 | 值 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. 在运行VS Code或远程主机的环境中设置三个环境变量。
1. 保存配置，启动新的Copilot会话。

查看所有服务器信任提示。 然后要求Copilot列出可用的[!DNL Marketo]通道以验证连接。

要在不使用引导式设置的情况下配置服务器，请在`~/.copilot/mcp-config.json`中将此条目添加到`mcpServers`，如果设置`COPILOT_HOME`，则在`$COPILOT_HOME/mcp-config.json`中添加此条目。 保留任何现有服务器：

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

本机Copilot配置使用`mcpServers`和`${MARKETO_CLIENT_ID}`引用。 编辑器管理的文件（如`.vscode/mcp.json`）使用单独的`servers`格式和`${env:MARKETO_CLIENT_ID}`引用。 Copilot配置不会直接读取这些文件；只能转发符合条件的定义。 不要将这两种格式混用。 查看[VS代码的MCP配置帮助](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}。

>[!TAB Copilot Studio]

### Copilot Studio

在添加MCP工具之前，为代理启用创新型编排。 使用自定义连接器定义所有三个必需的[!DNL Marketo]标头。 MCP载入向导的单个API密钥标头未提供所有三个值。

在代理的&#x200B;**[!UICONTROL Tools]**&#x200B;页面上，选择&#x200B;**[!UICONTROL Add a tool]** > **[!UICONTROL New tool]** > **[!UICONTROL Custom connector]**。 在Power Apps中，创建一个自定义连接器并使用&#x200B;**[!UICONTROL Swagger editor]**&#x200B;输入以下定义：

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

保存或更新连接器，然后返回Copilot Studio。 将连接器添加到代理中，并打开连接器的&#x200B;**[!UICONTROL Inputs]**&#x200B;部分。 将每个标头添加为输入，并从连接或受控Power Fx表达式提供其值。 请勿在OpenAPI定义和代理说明中包含凭据。

如果更新现有连接器的OpenAPI定义，请移除该连接器，并在使用该连接器的每个代理中重新添加它。 代理必须先刷新其连接器输入，更改才可用。

>[!IMPORTANT]
>
>Copilot Studio自定义标头支持在以`X-`开头的转发标头名称时出现问题。 验证所有三个精确的Marketo标头名称是否都可到达服务器。 如果标头未转发，请联系Microsoft支持部门；请勿重命名，因为Marketo MCP服务器需要这些名称。

请参阅[Microsoft帮助以将代理连接到现有MCP服务器](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"}和[在Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}中将自定义标头添加到MCP连接器。

>[!TAB Grean]

### Glean {#glean}

若要添加`https://marketo-mcp.adobe.io/mcp`，请按照[Grean的MCP服务器设置帮助](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}操作。 首先检查&#x200B;**[!UICONTROL Connectors]**&#x200B;目录。 对于自定义或未列出的服务器，请使用&#x200B;**[!UICONTROL Admin console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**。

[Glean支持团队必须配置下面的自定义标头](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"}。 在支持请求中包含服务器名称、URL和所需的标头名称，并协调凭据值的安全处理。 仅标准API密钥连接不提供所有三个标头。

| 标头 | 值 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 您的客户端ID |
| `X-Marketo-Client-Secret` | 您的客户端密码 |
| `X-Marketo-Munchkin-Id` | 您的Munchkin帐户ID |

在Glean确认标头处于活动状态后，请先通过只读请求测试连接，然后再将这些工具提供给其他用户。

>[!TAB 其他工具]

### 其他工具 {#other-tools}

Adobe承载[!DNL Marketo] MCP服务器并在公共URL上公开它。 任何支持通过可流式传输HTTP传输远程服务器的MCP客户端均连接到该客户端。
支持直接远程HTTP连接的客户端不需要桥接器或本地安装的服务器软件。 如果您的工具未在上面列出，请使用下面的连接详细信息来手动配置它。

**连接详细信息：**

| 设置 | 值 |
| ------- | ----- |
| 传输 | HTTP（可流式处理HTTP） |
| 服务器URL | `https://marketo-mcp.adobe.io/mcp` |

**身份验证标头：**

随每个请求发送所有三个标头。 在何处输入服务器URL和标头取决于您的工具，因此请查阅其MCP文档。

| 标头 | 值 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 您的客户端ID |
| `X-Marketo-Client-Secret` | 您的客户端密码 |
| `X-Marketo-Munchkin-Id` | 您的Munchkin帐户ID |

如果您的工具接受JSON配置，请从[Cursor](#cursor)或[VS代码](#vscode)示例开始，并调整键和环境变量语法以匹配您的工具的架构。

>[!ENDTABS]

连接后，请要求AI助手使用[!DNL Marketo] MCP服务器列出可用通道，而不更改任何数据。 检查工具调用及其响应，以确认请求使用了预期的服务器，并在没有连接或身份验证错误的情况下返回数据。

## 可用操作 {#available-operations}

使用连接的助手发现当前工具，而不是依赖固定的命令列表。 有关发现提示和客户端凭据限制，请参阅[发现可用的操作](mcp-server-operations.md#supported-operations)。

有关面向任务的示例，包括计划、营销策划、受众、表单和报表，请参阅[提示示例](mcp-server-operations.md#prompt-examples)。

## 故障排除

| 错误 | 原因 | 修复 |
| ------- | ------- | ----- |
| “未提供Marketo凭据” | `X-Marketo-Client-Id`、`X-Marketo-Client-Secret`或`X-Marketo-Munchkin-Id`中的一个或多个缺失。 | 验证您的配置中是否存在所有Marketo客户端凭据标头。 |
| “401未授权” | 您的凭据缺失、无效或已过期。 使用Marketo客户端凭据时，客户端ID或客户端密钥不正确。 使用IMS令牌时，令牌无效或过期。 | 验证验证方法的凭据。 对于客户端凭据，在&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**&#x200B;中重新检查&#x200B;**[!UICONTROL Client ID]**&#x200B;和&#x200B;**[!UICONTROL Client Secret]**。 对于IMS令牌，生成新令牌并更新`Authorization`标头。 |
| “403禁止访问” | 您的凭据有效，但您的[!DNL Marketo]实例未启用MCP访问。 | 请与您的[!DNL Marketo] MCP管理员联系，为您的Munchkin帐户ID启用MCP访问。 |
| “请求过多”（速率限制） | 您在短时间内发送的请求过多，或同时发送的请求过多，已达到[!DNL Marketo]实例的API限制。 | 减少一次发送的请求频度和数量，并在重试之前等待一小段时间。 使用专用API用户跟踪和管理您的配额。 |
| 连接超时或已拒绝 | 无法从您的网络访问MCP服务器。 | 确认您可以从环境访问服务器URL。 检查VPN要求（如果适用）。 |
| 工具调用返回空结果 | API用户缺少所请求资源类型的权限。 | 要求您的[!DNL Marketo]管理员检查API用户角色和权限。 |

## 安全性注意事项

>[!IMPORTANT]
>
>在[!DNL Marketo]中使用专用API用户，但仅具有您的工作所需的权限。 请勿重复使用管理员凭据进行API访问。

* **每个请求的凭据。** 客户端ID、客户端密钥和Munchkin ID将随每个请求以HTTP标头进行传输。 服务器不会保留客户凭据。
* **多租户隔离。** 每个请求都使用自己的凭据集。 您的数据不会与任何其他用户的会话相交。
* **Munchkin ID 允许列表。** 服务器仅接受已批准[!DNL Marketo]实例的请求。 使用未经授权的Munchkin ID的请求会被拒绝，并出现403错误。
* **API速率限制。** MCP服务器继承[!DNL Marketo]实例的API速率限制。 使用专用API用户跟踪和管理配额消耗。
* **将凭据保留在版本控制之外。** 使用客户端支持的密钥处理或环境变量语法。 语法因客户端而异，并且安装命令中的shell扩展仍可以将文本凭据保存到配置文件中。 保护个人配置文件以及存储库文件。

## 治理和数据保留

### 凭据处理

* 该服务不会保留客户凭据，客户端会根据请求提供这些凭据，这有助于限制服务中的凭据泄露。

### API交互模型

* 代理使用：代理使用MCP服务器调用支持的Marketo API。
* 身份验证模型对齐：此服务使用针对Marketo API记录的相同外部API身份验证模型。

### 身份验证和授权

* 最低权限：有效权限继承自分配给客户LaunchPoint服务的仅Marketo API用户，从而实现客户Marketo配置中的最低权限管理。
* 无服务器端令牌持久性：此服务继续避免在服务器端存储客户凭据或令牌。  

### 日志记录和监控

* 安全日志记录：结构化JSON日志通过Fluent Bit路由到Splunk，并具有敏感数据屏蔽和额外过滤功能以支持合规性要求。
* 审计支持：这些控制措施支持对服务可用性、安全相关事件和业务质量进行持续监测。
* 无服务器端密钥存储： MCP部署不存储客户凭据，客户端必须根据请求提供这些凭据。
* 令牌处理：访问令牌的生命周期短，令牌响应标记为no-store，并且令牌通过标准授权机制而不是查询字符串传输被接受。
* 基于角色的操作访问：管理部署访问通过Adobe基础架构角色和基于组的控件进行控制，而数据平面权限继承自客户的Marketo API用户配置。
* 审核和可观察性：启用了安全日志记录、掩蔽、监控和警报，以支持调查、服务运行状况跟踪和运营监督。
