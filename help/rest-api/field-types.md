---
title: 字段类型
feature: REST API
description: 包含定义、示例和格式的Marketo字段类型的完整列表，包括ISO 8601日期时间、文本区域限制、货币和布尔值。
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bff6d0849a64e77586d23687e70b085d829d2557
workflow-type: tm+mt
source-wordcount: '463'
ht-degree: 6%
---
# 字段类型

下表介绍了Marketo中可用的字段类型。 有关详细信息，请参阅[自定义字段类型术语表](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary)和按字段类型[&#128279;](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613)列出的Marketo字段限制。

| 字段类型 | 描述 | 示例 |
| --- | --- | --- |
| 日期时间 | 用于输入日期和时间。 遵循[W3C格式](https://www.w3.org/TR/NOTE-datetime) (ISO 8601)。 最佳实践是包括时区偏移。 完成日期加上小时和分钟： `YYYY-MM-DDThh:mm:ssTZD`，其中TZD为`+hh:mm`或`-hh:mm`注意：对于`updatedAt`和`createdAt`，某些资产API返回“Z+0000”作为TZD。 | 2010-05-07T15:41:32-05:00 |
| 电子邮件 | 接受电子邮件地址的字符串字段 | `<example@example.com>` |
| 浮点值 | 一个数字字段，包含实数并且可以使用小数位。 | 10.4 |
| 整数 | 整数 | 10 |
| 公式 | 其值通过处理潜在客户记录上存在的其他字段的数据而生成的字段。 它们不会导出，并且无法在Smart Campaigns中使用。 | 查看此[文章](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) |
| 百分比 | 以整数表示的百分比 | 30 |
| URL | 一个文本字段，用于限制对URL的输入，包括URL的协议。 | `<http://example.com/>` |
| 电话 | 电话号码 | 111-111-1111 |
| 文本区域 | 较长的文本。 | 支持最多30,000字节。 标准ASCII字符每个字符使用1个字节（最多允许30,000个字符）。 Unicode字符最多可每个字符使用4个字节（将允许的字符数减少到30,000个字符以下）。 |
| 字符串 | 较短的文本 | 文本最多255个字符 |
| 得分 | 可以使用“更改得分”流程步骤处理的整数字段 | 10 |
| 布尔值（以前为Checkbox） | 允许用户选择True（选中）或False（取消选中）值。 | True |
| 货币 | 浮动字段，表示为Marketo订阅选择的默认货币类型 | 10.40 |
| 日期 | 用于日期。 遵循W3C格式。 | 2010-05-07 |
| 参考 | 包含指向另一条记录的键（外键）的字符串字段。 | 联系公司 |

Date和DateTime值必须在`1000-01-01`到`9999-12-31`之间。
在转换到America/Chicago后，包含的DateTime范围是`1000-01-01T00:00:00`到`9999-12-31T23:59:59`。 日期值不会转换为时区。

在直接对象服务写入时，跳过此范围以外的ISO型`Date`和`DateTime`值。
更新将保留现有值，并使用默认值创建。
其他格式不正确的值将保留其现有处理。 发送显式`null`仅将该属性设置为SQL `NULL`，并且不会删除记录。
对于MktSync写入，超出范围`Date`和`DateTime`的值将作为显式`null`发送。
