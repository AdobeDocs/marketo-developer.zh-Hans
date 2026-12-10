---
title: 电子邮件模板
feature: REST API
description: 使用Marketo Asset REST API检索电子邮件模板，管理其内容和审批状态，并检查依赖项。
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# 电子邮件模板

电子邮件模板定义了创建电子邮件时使用的结构和可重用布局。

有关完整API架构，请参阅[电子邮件模板终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))。

使用新电子邮件设计器创建的电子邮件模板显示在v1电子邮件模板终结点响应中，如[获取电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`)。 某些字段为null或不完整。 有关完整的资源详细信息，请使用本文中的端点。 要列出电子邮件模板，请使用[筛选器终结点](#filter) (`GET /rest/asset/v2/emailtemplate/filter`)。

其资源`id`（例如，`699d693f27db741b95231274`）标识电子邮件模板。 在路径和以下字段中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

模板的Marketo ID在`externalId`中返回。

## 请求标头

要验证请求，请在`Authorization`标头中发送访问令牌。 有关详细信息，请参阅[身份验证](authentication.md)。 请求还需要`x-app-type`标头，设置为`marketo`：

电子邮件模板由其资产`id`标识（例如，`699d693f27db741b95231274`）。 在路径和以下字段中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

模板的Marketo ID在`externalId`中返回。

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
| [按Id获取电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | 模板工作区中的只读Assets或读写Assets |
| [批量获取电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | 每个模板的工作区中的只读Assets或读写Assets |
| [列出电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | 在请求的工作区（或`folderId`的工作区）中只读Assets或读写Assets |
| [创建电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | 在目标工作区中读写Assets |
| [更新电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | 在模板的工作区中读写Assets |
| [克隆电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | 在源模板的工作区和目标工作区中读写Assets |
| [更新电子邮件模板状态](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | 在模板的工作区中读写Assets |
| [删除电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | 在模板的工作区中读写Assets |
| [批量删除电子邮件模板](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | 在每个模板的工作区中读写Assets |
| [获取](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate)使用的电子邮件模板 | 只读Assets或读写Assets |
| [批量获取](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate)使用的电子邮件模板 | 只读Assets或读写Assets |

当请求同时提供`workspaceId`和`folderId`时，`workspaceId`必须匹配该文件夹的工作区。

## 响应

成功的响应包含`success`、`requestId`以及大多数端点的`result`。 大多数端点返回`result`作为[电子邮件模板对象](#email-template-object)的数组。 筛选器终结点返回[页面对象](#filter)，而删除终结点未返回`result`。

### 电子邮件模板对象

电子邮件模板对象包含以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `id` | 字符串 | 电子邮件模板的资产ID。 |
| `name` | 字符串 | 电子邮件模板名称。 |
| `description` | 字符串 | 电子邮件模板描述。 |
| `appType` | 字符串 | 资源的应用程序类型。 |
| `metadata` | 对象 | 资产的审核信息。 查看[元数据](#metadata)。 |
| `status` | 字符串 | 电子邮件模板的状态。 |
| `state` | 字符串 | 此版本电子邮件模板的状态。 |
| `virtualId` | 字符串 | 由所有版本的电子邮件模板共享的标识符。 |
| `associatedStates` | 数组 | 资产的版本/状态（例如，草稿或已批准）。 每个条目都包含`contentId`、`externalId`和`state`。 |
| `version` | 整数 | 电子邮件模板的版本号。 |
| `appData` | 对象 | 电子邮件模板的位置。 包含`editorType`、`folderId`和`workspaceId`。 |
| `externalId` | 字符串 | 电子邮件模板的Marketo ID。 |
| `scriptEngine` | 字符串 | 用于电子邮件模板的脚本引擎。 |
| `data` | 对象 | 电子邮件模板内容。 包含`html.body` （字符串）、`text.body` （字符串）和`text.syncFromHtml` （布尔值）。 返回者：<ul><li>按ID获取</li><li>批量获取</li><li>创建</li><li>更新</li><li>克隆</li><li>更新电子邮件模板状态</li></ul>筛选器未返回。 |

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

您可以按资源ID、ID列表或使用过滤器端点检索电子邮件模板元数据。

### 按ID

返回单个电子邮件模板，包括其内容。

#### 请求

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### 响应

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 批量获取

在单个请求中按ID检索多个电子邮件模板，包括其内容。 `assetIds`为必填项。 每个请求最多接受20个资源。

#### 请求

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 响应

响应与[By ID](#by-id)的格式相同，在`result`中每个资产有一个[电子邮件模板对象](#email-template-object)。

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
| `name` | 字符串 | 按电子邮件模板名称筛选结果。 |
| `sortKey` | 字符串 | 选择用于排序结果的字段。 |
| `sortOrder` | 字符串 | 设置排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布尔 | 将结果限制为当前用户创建的资源。 |
| `isModifiedByMe` | 布尔 | 将结果限制到当前用户上次修改的资源。 |
| `scriptEngine` | 字符串 | 按脚本引擎配置筛选结果。 |
| `isValueNonNullable` | 字符串 | 根据值是否不可为空进行筛选。 |
| `includeArchived` | 布尔 | 结果中包含已存档的资产。 |

要按名称查找模板，请使用`name`参数。

#### 请求

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 响应

`result`是一个页面对象，包含`totalItems`、`pageSize`、`currentPage`和[电子邮件模板对象](#email-template-object)的`items`数组。 项目不包括`data`。

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 创建

要创建电子邮件模板，请发送JSON有效负载。 `name`和`appData`是必需的。 `appData`必须至少包括`folderId`或`workspaceId`之一。

### 创建字段

请求接受以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `name` | 字符串 | 必需。 电子邮件模板名称。 |
| `description` | 字符串 | 电子邮件模板描述。 |
| `appData` | 对象 | 必需。 模板的存储位置及编辑方式： `editorType`、`folderId`、`workspaceId`。 |
| `data` | 对象 | 电子邮件模板内容： `html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | 对象 | 编辑器上下文： `dynamicContent`。 |

### 请求

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### 响应

将创建的电子邮件模板作为[电子邮件模板对象](#email-template-object)返回，格式与[By ID](#by-id)相同。

## 更新

要更新模板，请指定其资产ID并发送要更改的字段。 所有属性都是可选的。 请求接受以下字段，如[创建](#create)中所述：

* `name`
* `description`
* `data`
* `editorContext`

### 请求

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### 响应

将更新的电子邮件模板作为[电子邮件模板对象](#email-template-object)返回，格式与[By ID](#by-id)相同。

## 管理状态

电子邮件模板使用草稿和批准的生命周期。 要更改模板的审批状态，请使用状态转换端点。 `contentId`和`action`是必需的。

有效的`action`值为：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 请求

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### 响应

在过渡后返回电子邮件模板，作为[电子邮件模板对象](#email-template-object)，格式与[By ID](#by-id)相同。

## 克隆

要创建现有模板的副本，请使用克隆端点。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是可选的。

`newAsset.appData`标识目标文件夹或工作区。 它必须至少包括`folderId`或`workspaceId`之一。 当两者都提供时，`workspaceId`必须与文件夹的工作区匹配。

### 请求

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### 响应

将新电子邮件模板作为[电子邮件模板对象](#email-template-object)返回，格式与[By ID](#by-id)相同。

## 删除

要删除模板，请指定其资产ID。

### 请求

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端点采用路径中的模板ID，并且不定义请求正文。

### 响应

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### 批量删除

在一个请求中按ID删除多个电子邮件模板。 `assetIds`为必填项。 每个请求最多接受20个资源。

要删除即使其他资源引用这些资源，请将`ignoreUsedBy`设置为`true`。

#### 请求

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## 使用者

要检索引用模板的资源，请使用`usedby`端点。 `assetId`为必填项。 `pageIndex`、`pageSize`和`type`是可选的。

### 请求

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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
  "requestId": "9d4f#1900ab140f3",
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

返回是否使用了每个指定的电子邮件模板以及使用的位置数(`count`)。 它不会返回引用资产本身。 `assetIds`为必填项。 每个请求最多接受50个资源。

#### 请求

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 响应

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 注释

* 批量获取和批量删除接受每个请求最多20个资源。 使用的批量最多接受50个。
* 筛选器终结点的`pageSize`的最大值为50。
* 对可用字段的完整架构使用[终结点引用](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))。
