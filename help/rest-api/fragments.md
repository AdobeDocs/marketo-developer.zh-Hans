---
title: 片段
feature: REST API
description: 使用Marketo Asset REST API检索片段，管理其内容和审批状态，并检查依赖项。
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# 片段

片段是可重复使用的内容资产，可由其他资产（如电子邮件）引用。

有关完整API架构，请参阅[片段终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))。

使用新电子邮件设计器创建的片段可能会显示在v1代码片段端点响应中，如[获取代码片段](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`)。 某些字段可能为null或不完整。 有关完整的资源详细信息，请使用本文中的端点。 若要列出片段，请使用[筛选器终结点](#filter) (`GET /rest/asset/v2/fragment/filter`)。

片段由其资产`id`标识（例如，`699d6a06ee4ffd32f6a3604a`）。 在路径和以下字段中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

片段的Marketo ID在`externalId`中返回。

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
| [按ID获取片段](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | 片段工作区中的只读Assets或读写Assets |
| [批量获取片段](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | 每个片段的工作区中的只读Assets或读写Assets |
| [列表片段](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | 在请求的工作区（或`folderId`的工作区）中只读Assets或读写Assets |
| [创建片段](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | 在目标工作区中读写Assets |
| [更新片段](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | 在片段的工作区中读写Assets |
| [克隆片段](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | 在源片段的工作区和目标工作区中读写Assets |
| [更新片段状态](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | 在片段的工作区中读写Assets |
| [删除片段](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | 在片段的工作区中读写Assets |
| [批量删除片段](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | 在每个片段的工作区中读写Assets |
| [获取由](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment)使用的片段 | 只读Assets或读写Assets |
| [批量获取](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment)使用的片段 | 只读Assets或读写Assets |

当请求同时提供`workspaceId`和`folderId`时，`workspaceId`必须匹配该文件夹的工作区。

## 响应

成功的响应包含`success`、`requestId`以及大多数端点的`result`。 大多数端点返回`result`作为[片段对象](#fragment-object)的数组。 筛选器终结点返回[页面对象](#filter)，而删除终结点未返回`result`。

### 片段对象

片段对象包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `id` | 字符串 | 片段的资产ID。 |
| `name` | 字符串 | 片段名称。 |
| `description` | 字符串 | 片段描述。 |
| `appType` | 字符串 | 资源的应用程序类型。 |
| `metadata` | 对象 | 资产的审核信息。 查看[元数据](#metadata)。 |
| `settings` | 对象 | 片段设置。 包含`fragmentType` （字符串）、`fragmentSubType` （字符串）和`supportedChannels` （字符串数组）。 |
| `thumbnail` | 对象 | 包含`url`：缩略图图像，通常是base64编码的数据URI。 |
| `status` | 字符串 | 片段的状态。 |
| `state` | 字符串 | 此版本片段的状态。 |
| `virtualId` | 字符串 | 由片段的所有版本共享的标识符。 |
| `associatedStates` | 数组 | 资产的版本/状态（例如，草稿或已批准）。 每个条目都包含`contentId`、`externalId`和`state`。 |
| `appData` | 对象 | 片段的位置。 包含`editorType`、`folderId`和`workspaceId`。 |
| `externalId` | 字符串 | 片段的Marketo ID。 |
| `editorContext` | 对象 | 编辑器上下文。 包含`dynamicContent`（对象）。 |
| `scriptEngine` | 字符串 | 用于片段的脚本引擎。 |
| `themeId` | 字符串 | 与片段关联的主题ID。 |
| `data` | 对象 | 片段内容。 包含`html.body` （字符串）、`text.body` （字符串）和`text.syncFromHtml` （布尔值）。 返回者：<ul><li>按ID获取</li><li>批量获取</li><li>创建</li><li>更新</li><li>克隆</li><li>更新片段状态</li></ul>筛选器未返回。 |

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

您可以按资产ID、ID列表或使用过滤器端点检索片段元数据。

### 按ID

返回单个片段，包括其内容。

#### 请求

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### 响应

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 批量获取

在单个请求中按ID检索多个片段，包括其内容。 `assetIds`为必填项。 每个请求最多接受20个资源。

#### 请求

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 响应

响应与[By ID](#by-id)的格式相同，在`result`中每个资源有一个[片段对象](#fragment-object)。

### 筛选条件

过滤器端点可在工作区中搜索。 `workspaceId`参数是必需的。

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| `workspaceId` | 字符串 | 必需。 用于限定筛选请求范围的Workspace标识符。 |
| `folderId` | 字符串 | 将结果过滤到单个文件夹或程序。 |
| `folderType` | 字符串 | `folderId`的类型： `Folder`或`Program`。 |
| `status` | 字符串数组 | 按一个或多个状态过滤的重复参数。 |
| `pageIndex` | 整数 | 分页结果的页面索引从零开始。 |
| `pageSize` | 整数 | 每页返回的最大结果数。 最大值为50。 |
| `createdAtStart` | 字符串 | 返回在此时间戳之上或之后创建的资产。 |
| `createdAtEnd` | 字符串 | 返回在此时间戳或之前创建的资源。 |
| `modifiedAtStart` | 字符串 | 返回在此时间戳或之后修改的资源。 |
| `modifiedAtEnd` | 字符串 | 返回在此时间戳或之前修改的资源。 |
| `name` | 字符串 | 按片段名称筛选结果。 |
| `fragmentType` | 字符串 | 按片段类型筛选结果。 |
| `sortKey` | 字符串 | 选择用于排序结果的字段。 |
| `sortOrder` | 字符串 | 设置排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布尔 | 将结果限制为当前用户创建的资源。 |
| `isModifiedByMe` | 布尔 | 将结果限制到当前用户上次修改的资源。 |
| `scriptEngine` | 字符串 | 按脚本引擎配置筛选结果。 |
| `isValueNonNullable` | 字符串 | 根据值是否不可为空进行筛选。 |
| `includeArchived` | 布尔 | 结果中包含已存档的资产。 |

要按名称查找片段，请使用`name`参数。

#### 请求

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 响应

`result`是一个页面对象，它包含`totalItems`、`pageSize`、`currentPage`和[片段对象](#fragment-object)的`items`数组。 项目不包括`data`。

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 创建

要创建片段，请发送JSON有效负载。 需要`name`、`appData`和`settings`。 `appData`必须至少包括`folderId`或`workspaceId`之一，且`settings`必须包括`fragmentType`和`supportedChannels`。

### 创建字段

请求接受以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `name` | 字符串 | 必需。 片段名称。 |
| `description` | 字符串 | 片段描述。 |
| `appData` | 对象 | 必需。 片段的存储位置以及编辑方式： `editorType`、`folderId`、`workspaceId`。 |
| `settings` | 对象 | 必需。`fragmentType` （必需）标识片段类别。 `fragmentSubType`进一步定义片段格式。`supportedChannels` （必需）列出可用于片段的渠道。 |
| `data` | 对象 | 片段内容： `html.body`，`text.body`，`text.syncFromHtml`。 |
| `editorContext` | 对象 | 编辑器上下文： `dynamicContent`。 |

### 请求

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### 响应

将创建的片段作为[片段对象](#fragment-object)返回，格式与[By ID](#by-id)相同。

## 更新

要更新片段，请指定其资产ID并发送要更改的字段。 所有属性都是可选的，不需要任何`settings`字段。 请求接受以下字段，如[创建](#create)中所述：

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### 请求

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### 响应

将更新的片段作为[片段对象](#fragment-object)返回，格式与[By ID](#by-id)相同。

## 管理状态

片段使用草稿和批准的生命周期。 要更改片段的审批状态，请使用状态转换端点。 `contentId`和`action`是必需的。

有效的`action`值为：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 请求

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### 响应

将过渡后的片段作为[片段对象](#fragment-object)返回，格式与[By ID](#by-id)相同。

## 克隆

要创建现有片段的副本，请使用克隆端点。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是可选的。

`newAsset.appData`标识目标文件夹或工作区。 它必须至少包括`folderId`或`workspaceId`之一。 当两者都提供时，`workspaceId`必须与文件夹的工作区匹配。

### 请求

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### 响应

将新片段作为[片段对象](#fragment-object)返回，格式与[By ID](#by-id)相同。

## 删除

要删除片段，请指定其资产ID。

### 请求

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端点采用路径中的片段ID，并且不定义请求正文。

### 响应

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### 批量删除

在一个请求中按ID删除多个片段。 `assetIds`为必填项。 每个请求最多接受20个资源。

要删除即使其他资源引用这些资源，请将`ignoreUsedBy`设置为`true`。

#### 请求

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## 使用者

要检索引用片段的资源，请使用`usedby`端点。 `assetId`为必填项。 `pageIndex`、`pageSize`和`type`是可选的。

### 请求

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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

```json
{
  "success": true,
  "requestId": "6a1c#1900ab15134",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 批量使用者

返回是否使用了每个指定的片段以及使用的位置数(`count`)。 它不会返回引用资产本身。 `assetIds`为必填项。 每个请求最多接受50个资源。

#### 请求

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 注释

* 批量获取和批量删除接受每个请求最多20个资源。 使用的批量最多接受50个。
* 筛选器终结点的`pageSize`的最大值为50。
* 对可用字段的完整架构使用[终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))。
