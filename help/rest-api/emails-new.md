---
title: 电子邮件
feature: REST API
description: 使用Marketo Asset REST API检索电子邮件、管理其内容和审批状态并检查依赖项。
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 10%
---
# 电子邮件

电子邮件是定义消息元数据和内容配置的资产记录。 它们还定义设置和审批状态。

有关完整API架构，请参阅[电子邮件终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))。

使用新电子邮件设计器创建的电子邮件可能会显示在v1电子邮件终结点响应中，如[获取电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`)。 某些字段可能为null或不完整。 有关完整的资源详细信息，请使用本文中的端点。 若要列出电子邮件，请使用[筛选器终结点](#filter) (`GET /rest/asset/v2/email/filter`)。

电子邮件通过其Marketo电子邮件ID进行标识（例如，`146`）。 在路径和以下字段中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

## 请求标头 {#access}

要验证请求，请在`Authorization`标头中发送访问令牌。 有关详细信息，请参阅[身份验证](authentication.md)。 请求还需要`x-app-type`标头，设置为`marketo`：

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## 权限

对于仅限API的用户，将检查每个工作区的权限。 API角色必须在包含资产的工作区中授予权限。

| 终结点 | 所需权限 |
| --- | --- |
| [按Id获取电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | 电子邮件工作区中的只读Assets或读写Assets |
| [批量获取电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | 每封电子邮件工作区中的只读Assets或读写Assets |
| [列出电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | 在请求的工作区（或`folderId`的工作区）中只读Assets或读写Assets |
| [创建电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | 在目标工作区中读写Assets |
| [更新电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | 在电子邮件的工作区中读写Assets |
| [克隆电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | 在源电子邮件的工作区和目标工作区中读写Assets |
| [更新电子邮件状态](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | 在电子邮件的工作区中读写Assets |
| [删除电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | 在电子邮件的工作区中读写Assets |
| [批量删除电子邮件](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | 在每封电子邮件的工作区中读写Assets |
| [获取](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email)使用的电子邮件 | 只读Assets或读写Assets |
| [批量获取](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email)使用的电子邮件 | 只读Assets或读写Assets |

当请求将`workspaceId`与`folderId`或`programId`一起提供时，`workspaceId`必须匹配该文件夹或程序的工作区。

## 响应

成功的响应包含`success`、`requestId`以及大多数端点的`result`。 大多数端点返回`result`作为[电子邮件对象](#email-object)的数组。 筛选器终结点返回[页面对象](#filter)，而删除终结点未返回`result`。

### 电子邮件对象

电子邮件对象包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `id` | 字符串 | 电子邮件的Marketo ID。 |
| `name` | 字符串 | 电子邮件名称。 |
| `description` | 字符串 | 电子邮件描述。 |
| `appType` | 字符串 | 资源的应用程序类型。 |
| `headers` | 对象 | 消息标头。 查看[标头](#headers)。 |
| `metadata` | 对象 | 资产的审核信息。 查看[元数据](#metadata)。 |
| `settings` | 对象 | 电子邮件设置。 查看[设置](#settings)。 |
| `status` | 字符串 | 电子邮件的状态。 |
| `state` | 字符串 | 此版本电子邮件的状态。 |
| `virtualId` | 字符串 | 由所有版本的电子邮件共享的标识符。 |
| `associatedStates` | 数组 | 资产的版本/状态（例如，草稿或已批准）。 每个条目都包含`contentId`、`externalId`和`state`。 |
| `appData` | 对象 | 电子邮件的位置和项目上下文。 查看[应用程序数据](#app-data)。 |
| `templateId` | 字符串 | 电子邮件所基于的电子邮件模板的ID。 |
| `externalId` | 字符串 | 电子邮件的外部标识符。 |
| `editorContext` | 对象 | 编辑器上下文。 包含`dynamicContent`（对象）。 |
| `scriptEngine` | 字符串 | 用于电子邮件的脚本引擎。 |
| `data` | 对象 | 电子邮件内容。 包含`html.body` （字符串）、`text.body` （字符串）和`text.syncFromHtml` （布尔值）。 返回者：<ul><li>按ID获取</li><li>批量获取</li><li>创建</li><li>更新</li><li>克隆</li><li>更新电子邮件状态</li></ul>筛选器未返回。 |

#### 标头

邮件标头包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `subject` | 字符串 | 电子邮件主题。 创建时必需。 |
| `fromName` | 字符串 | 发件人姓名。 |
| `fromEmail` | 字符串 | 发件人电子邮件地址。 |
| `replyEmail` | 字符串 | 回复电子邮件地址。 |
| `preheader` | 字符串 | 标头文本。 |
| `ccEmails` | 字符串数组 | 抄送收件人。 |

#### 元数据

元数据包含以下审核字段：

| 字段 | 类型 |
| --- | --- |
| `createdBy` | 字符串 |
| `createdAt` | 字符串 |
| `createdById` | 字符串 |
| `createdByAepId` | 字符串 |
| `modifiedBy` | 字符串 |
| `modifiedAt` | 字符串 |
| `modifiedById` | 字符串 |
| `modifiedByAepId` | 字符串 |

#### 设置

下表显示了请求中接受并在响应中返回的设置：

| 字段 | 类型 | 请求 | 响应 |
| --- | --- | --- | --- |
| `isOperational` | 布尔 | 是 | 是 |
| `isTextOnly` | 布尔 | 是 | 是 |
| `isWebPageView` | 布尔 | 是 | 是 |
| `enableUrlTracking` | 布尔 | 是 | 是 |
| `brandedDomain` | 字符串 | 是 | 是 |
| `dedicatedIp` | 字符串 | 是 | 否 |
| `disableOpenTracking` | 布尔 | 否 | 是 |

#### 应用程序数据

应用程序数据描述电子邮件的位置和程序上下文：

| 字段 | 类型 | 请求 | 响应 | 描述 |
| --- | --- | --- | --- | --- |
| `editorType` | 字符串 | 是 | 是 | 编辑器类型。 |
| `workspaceId` | 字符串 | 是 | 是 | Workspace ID。 |
| `folderId` | 字符串 | 是 | 是 | 文件夹ID。 |
| `programId` | 字符串 | 是 | 是 | 项目ID。 在响应中，仅当电子邮件位于项目下时才会显示。 |
| `programName` | 字符串 | 否 | 是 | 项目名称。 仅当电子邮件位于项目下时才会出现。 |
| `programType` | 字符串 | 否 | 是 | 项目类型。 仅当电子邮件位于项目下时才会出现。 |

### 错误数

错误响应包含`success`、`requestId`和`errors`数组。 每个条目可以包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `key` | 字符串 | 错误键。 |
| `message` | 字符串 | 错误消息。 |
| `code` | 字符串 | 错误代码。 |
| `dynamicMessage` | 字符串 | 包含动态值的错误消息。 |
| `type` | 字符串 | 条目的严重性： `info`、`warning`或`error`。 |
| `source` | 字符串 | 条目的来源。 示例包括：<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | 字符串 | 错误消息。 |
| `errorPosition` | 对象 | 条目引用的内容中的位置（用于脚本/验证错误）。 |

## 查询

按Marketo电子邮件ID、ID列表或使用过滤器端点检索电子邮件元数据。

### 按ID

返回单个电子邮件，包括其内容。

#### 请求

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### 响应

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 批量获取

在单个请求中按ID检索多个电子邮件，包括其内容。 `assetIds`为必填项。 每个请求最多接受20个资源。

#### 请求

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 响应

响应与[By ID](#by-id)的格式相同，在`result`中每个资源有一个[电子邮件对象](#email-object)。

### 筛选条件

过滤器端点可在工作区中搜索并支持其他查询参数。 `workspaceId`为必填项。

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| `workspaceId` | 字符串 | 必需。 用于限定筛选请求范围的Workspace标识符。 |
| `folderId` | 字符串 | 将结果过滤到单个文件夹或程序。 |
| `folderType` | 字符串 | `folderId`的类型： `Folder`或`Program`。 |
| `status` | 字符串数组 | 按一个或多个电子邮件状态进行过滤的重复参数。 |
| `pageIndex` | 整数 | 分页结果的页面索引从零开始。 |
| `pageSize` | 整数 | 每页返回的最大结果数。 最大值为50。 |
| `createdAtStart` | 字符串 | 返回在此时间戳之上或之后创建的资产。 |
| `createdAtEnd` | 字符串 | 返回在此时间戳或之前创建的资源。 |
| `modifiedAtStart` | 字符串 | 返回在此时间戳或之后修改的资源。 |
| `modifiedAtEnd` | 字符串 | 返回在此时间戳或之前修改的资源。 |
| `name` | 字符串 | 按电子邮件名称筛选结果。 |
| `sortKey` | 字符串 | 选择用于排序结果的字段。 |
| `sortOrder` | 字符串 | 设置排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布尔 | 将结果限制为当前用户创建的资源。 |
| `isModifiedByMe` | 布尔 | 将结果限制到当前用户上次修改的资源。 |
| `templateId` | 字符串 | 按模板标识符过滤结果。 |
| `scriptEngine` | 字符串 | 按脚本引擎配置筛选结果。 |
| `isValueNonNullable` | 字符串 | 根据值是否不可为空进行筛选。 |
| `includeArchived` | 布尔 | 结果中包含已存档的资产。 |

要按名称查找电子邮件，请使用`name`参数。

#### 请求

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 响应

`result`是一个页面对象，包含`totalItems`、`pageSize`、`currentPage`和[电子邮件对象](#email-object)的`items`数组。 项目不包括`data`。

`totalItems`计数包含A/B测试变体。 但是，`items`中未返回A/B测试变体电子邮件本身。

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 创建

要创建电子邮件，请发送JSON有效负荷。 需要`name`、`appData`和`headers`。 `headers.subject`是必需的，并且`appData`必须至少包括`folderId`、`workspaceId`或`programId`之一。

### 创建字段

请求接受以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `name` | 字符串 | 必需。 电子邮件名称。 |
| `description` | 字符串 | 电子邮件描述。 |
| `appData` | 对象 | 必需。 电子邮件的创建位置及编辑方式。 查看请求字段的[应用程序数据](#app-data)。 |
| `headers` | 对象 | 必需。 消息标头。 `subject`为必填项。 有关字段，请参阅[标头](#headers)。 |
| `settings` | 对象 | 电子邮件设置。 有关请求字段，请参阅[设置](#settings)。 |
| `data` | 对象 | 电子邮件内容： `html.body`，`text.body`，`text.syncFromHtml`。 |
| `editorContext` | 对象 | 编辑器上下文： `dynamicContent`。 |
| `templateId` | 字符串 | 从中创建电子邮件的电子邮件模板的ID。 提供后，模板的内容将覆盖在请求中发送的任何`data`。 |

### 请求

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### 响应

将创建的电子邮件作为[电子邮件对象](#email-object)返回，格式与[By ID](#by-id)相同。

## 更新

要更新电子邮件，请指定其Marketo电子邮件ID，并发送要更改的字段。 所有属性都是可选的，且不需要标题字段。 请求接受以下字段，如[创建](#create)中所述：

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

提供`templateId`后，模板的内容会覆盖电子邮件的现有内容以及请求中发送的任何`data`。

### 请求

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### 响应

将更新的电子邮件作为[电子邮件对象](#email-object)返回，格式与[By ID](#by-id)相同。

## 管理状态

电子邮件使用草稿和批准的生命周期。 要更改电子邮件的审批状态，请使用状态转换端点。 `contentId`和`action`是必需的。

有效的`action`值为：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 请求

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### 响应

将过渡后的电子邮件作为[电子邮件对象](#email-object)返回，格式与[By ID](#by-id)相同。

## 克隆

要创建现有电子邮件的副本，请使用克隆端点。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是可选的。

`newAsset.appData`标识目标文件夹、项目或工作区。 它必须至少包括`folderId`、`workspaceId`或`programId`中的一个。 当`workspaceId`与`folderId`或`programId`一起提供时，它必须与该文件夹或程序的工作区匹配。

### 请求

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### 响应

将新电子邮件作为[电子邮件对象](#email-object)返回，格式与[By ID](#by-id)相同。

## 删除

要删除电子邮件，请指定其Marketo电子邮件ID。

### 请求

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端点采用路径中的资源`id`，并且不定义请求正文。

### 响应

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### 批量删除

在一个请求中按ID删除多封电子邮件。 `assetIds`为必填项。 每个请求最多接受20个资源。

要删除即使其他资源引用这些资源，请将`ignoreUsedBy`设置为`true`。

#### 请求

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## 使用者

要检索引用电子邮件的资源，请使用`usedby`端点。 `assetId`为必填项。 `pageIndex`、`pageSize`和`type`是可选的。

### 请求

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### 响应

`result`是一个引用资源的数组。 每个条目都包含以下字段：

* `id`
* `name`
* `appData`，包含`editorType`、`folderId`和`workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails`包含`totalItems`、`pageSize`和`currentPage`。

以下响应适用于没有其他资产引用的电子邮件：

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 批量使用者

返回是否使用了每个指定的电子邮件以及使用的位置数(`count`)。 它不会返回引用资产本身。 `assetIds`为必填项。 每个请求最多接受50个资源。

#### 请求

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 注释

* 批量获取和批量删除接受每个请求最多20个资源。 使用的批量最多接受50个。
* 筛选器终结点的`pageSize`的最大值为50。
* 对可用字段的完整架构使用[终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))。
