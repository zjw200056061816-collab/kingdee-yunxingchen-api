---
name: kingdee-yunxingchen-api
description: 查询金蝶云星辰开放 API 文档，按业务单据、动作或请求路径定位接口，核对签名、请求字段、响应结构与返回码，并根据官方示例编写对接代码。
---

# 金蝶云星辰 API

从「指导文档 › 开发指南」开始接入。先创建应用，获取授权信息，用 `clientId`、`app_key`、`app_secret` 换取账套的 `app-token`，再根据授权返回的 `domain` 组装路由头并签名调用业务接口。[本地开发指南](references/docs/指导文档/开发指南.md) · [金蝶官方开发指南](https://open.jdy.com/#/files/api/detail?index=3&categrayId=3cc8ee9a663e11eda5c84b5d383a2b93&id=adfe4a24712711eda0b307c6992ee459)

## 查找接口

按接口名、单据类型或 URL 路径搜索[文档总索引](references/index.md)。同一请求路径可能同时用于 GET 列表和 POST 保存，用业务动作和 HTTP 方法共同定位。已知业务领域时，直接打开对应的分类索引。

[指导文档](references/categories/指导文档.md) · [审批流](references/categories/审批流.md) · [进销存云](references/categories/进销存云.md) · [自定义云](references/categories/自定义云.md) · [财税云](references/categories/财税云.md) · [零售云](references/categories/零售云.md) · [生产云](references/categories/生产云.md) · [基础资料](references/categories/基础资料.md) · [系统设置](references/categories/系统设置.md)

查客户列表时，以具体接口的「基本信息」为准，使用 `GET /jdy/v2/bd/customer`。开发指南中的 curl 示例对同一路径使用了 POST。[客户列表接口](references/docs/基础资料/业务资料/客户/客户列表.md)

## 对接与答疑

- 根据账套的产品版本，在开发指南中核对业务模块的可用范围。
- 涉及签名、授权或公共返回码时，按接口正文指向的名称打开[接口引用的公共指南](references/linked-guides/index.md)。
- 写请求时从该接口正文读取 HTTP 方法、地址、必填项和字段类型，再按请求示例组织 headers、查询参数或请求体。解析返回值时结合响应参数表和响应示例。
- 审核、反审核或删除单据时，先查目标单据页的用途说明及它引用的[通用操作接口](references/docs/系统设置/通用操作（审核／反审核／删除）.md)，核对单据类型和支持的动作。
- 回答时给出接口名称、方法、路径及所用字段，附上正文开头的金蝶原文链接。原文未列明的参数或条件应说明待确认。
