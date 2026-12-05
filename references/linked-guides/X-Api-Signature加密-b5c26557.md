# X-Api-Signature加密

官方文档 ID　`b5c26557da9d11ed8e36f9799578d2e1`

官方更新时间　2025-06-05 21:34（北京时间）

[金蝶开放平台原文](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=b5c26557da9d11ed8e36f9799578d2e1&noside=true)

离线配图（按原文顺序）　[图1](../../assets/images/f8d45b58-67d7-11ee-bcbf-91205be169bf.png) · [图2](../../assets/images/12086193-67d8-11ee-a5e4-f7ed1330db03.png) · [图3](../../assets/images/25e874e1-86f7-11ef-8d13-aba53895a741.jpg)

---

### 前置条件

- 请求接口必须确定请求的应用身份，如没有请先[**创建应用**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=eb5f1404d9dd11ed8e36016f0b230280)

- 开放平台提供6种常用语言的X-Api-Signature加密SDK，其他语言，请自行按照本文提供的加密规则加密处理。
- [**鉴权SDK下载及使用示例**](https://open.jdy.com/#/files/api/detail?id=4cf2d58de4cb11ed9ac3573b9f21fe30&noside=true)
### 调试页面
[**点击签名调试**](https://open.jdy.com/#/files/api/sign?id=b5c26557da9d11ed8e36f9799578d2e1&noside=true)

### 请求示例


以[**换取app-token**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=9076d1a6da9d11ed8e36874bed64e0be)为示例，<font color=#dd000>实际参数请根据实际接口要求为准</font>

- 请求方式：GET
- 请求链接：https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token

- headers参数

| 参数名称           | 参数示例                    |
| ------------------ | --------------------------- |
| Content-Type       | application/json            |
| X-Api-ClientID     | 200421                      |
| X-Api-Auth-Version | 2.0                         |
| X-Api-TimeStamp    | 1670305063559               |
| X-Api-SignHeaders  | X-Api-TimeStamp,X-Api-Nonce |
| X-Api-Nonce        | 4427456950                  |
| X-Api-Signature    | 根据下文规则生成                |

- params参数

| 参数名称      | 参数示例                                                     |
| ------------- | ------------------------------------------------------------ |
| app_key       | bVZgAZOv1                                                    |
| app_signature | MzZlYTk0ODk4MWZlNjdiODNmNWU4YzViNzYxNGM5MTFlOGJkN2NjMzk0MTJkZGNhZGM0NzZhN2YxZDJmOTlkZA== |
<font color=#dd000>params参数需要进行url编码，避免实际接口请求传输中特殊符号被转义</font>

- 请求示例

```json
curl --location --request GET 'https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token?app_key=bVZgAZOv1&app_signature=MzZlYTk0ODk4MWZlNjdiODNmNWU4YzViNzYxNGM5MTFlOGJkN2NjMzk0MTJkZGNhZGM0NzZhN2YxZDJmOTlkZA%3D%3D' \
--header 'Content-type: application/json;charset=utf-8' \
--header 'X-Api-ClientID: 200421' \
--header 'X-Api-Auth-Version: 2.0' \
--header 'X-Api-TimeStamp: 1670305063559' \
--header 'X-Api-Nonce: 4427456950' \
--header 'X-Api-SignHeaders: X-Api-TimeStamp,X-Api-Nonce' \
--header 'X-Api-Signature: 根据下文规则生成' \
```
<font color=#dd000>X-Api-Signature还需要根据请求示例及以下规则生成</font>


### X-Api-Signature生成规则

- 准备签名原文：

1. 请求方式（POST、GET、DELETE等均为<font color=#dd000>大写</font>）

  2. 请求地址的path部分（示例：https://api.kingdee.com<font color=#dd000>/jdyconnector/app_management/kingdee_auth_token</font>，取红色部分，进行url编码）
   3. params请求参数（<font color=#dd000>进行两次url编码（编码后字母应是大写，下同）</font>，加密时**按参数名ASCII码升序顺序进行排序**，实际请求参数顺序<font color=#dd000>必须一致</font>）
   4. headers请求参数（只需要x-api-nonce、x-api-timestamp参与加密，<font color=#dd000>必须小写</font>）
   5. 拼接得到签名原文，每段签名字符拼接均需要换行符（<font color=#dd000>x-api-timestamp时间戳后需要换行符</font>）

```json
GET
%2Fjdyconnector%2Fapp_management%2Fkingdee_auth_token
app_key=bVZgAZOv1&app_signature=MzZlYTk0ODk4MWZlNjdiODNmNWU4YzViNzYxNGM5MTFlOGJkN2NjMzk0MTJkZGNhZGM0NzZhN2YxZDJmOTlkZA%253D%253D
x-api-nonce:4427456950
x-api-timestamp:1670305063559

```

无params请求参数时需传空签名字符

```
GET
%2Fjdyconnector%2Fapp_management%2Fkingdee_auth_token

x-api-nonce:4427456950
x-api-timestamp:1670305063559

```

- 加密签名原文生成X-Api-Signature

假设

```json
clientId: 200421
clientSecret: f2adcfef73369bfc4e1384677d38a0ff
```

以clientSecret作为密钥，使用HMAC-SHA256算法对签名字符串进行加密以16进制格式输出
[**示例**](http://www.metools.info/code/c25.html)：

![7.png](https://v7-oss.oss-cn-hangzhou.aliyuncs.com/jdyattachmentimage/10001/picture/banner/f8d45b58-67d7-11ee-bcbf-91205be169bf.png?Expires=1796832007&OSSAccessKeyId=LTAIS4GEFAHOaSdj&Signature=rRbSmEez8kxBoRGhb17THGYRFMA%3D)


进行Base64编码，获得X-Api-Signature
[**示例**](https://c.runoob.com/front-end/693/)：

![8.png](https://v7-oss.oss-cn-hangzhou.aliyuncs.com/jdyattachmentimage/10001/picture/banner/12086193-67d8-11ee-a5e4-f7ed1330db03.png?Expires=1796832007&OSSAccessKeyId=LTAIS4GEFAHOaSdj&Signature=mlgoZkfWfXvh5EH8%2BPNkdaVKi3k%3D)


```
OTFiZTliNDFiMjNkYTI3YzVhNzg4MDI4ZGU3MWY1ZTA5ZTk1NjVlNGM1YTI1ZjIxY2Y5YTA3ZGY2OGI1MGQ1MQ==
```
为了帮助您更清晰地理解X-Api-Signature的生成过程，以下流程图，详细展示了从准备签名原文到最终生成X-Api-Signature的每一步操作：

![xapisignature获取流程图留下半部分.jpg](https://v7-oss.oss-cn-hangzhou.aliyuncs.com/jdyattachmentimage/10001/picture/banner/25e874e1-86f7-11ef-8d13-aba53895a741.jpg?Expires=1796832007&OSSAccessKeyId=LTAIS4GEFAHOaSdj&Signature=6I0SeX3Ighm1iuDqqfDfA2wrUNc%3D)


### 完整请求
补充生成的X-Api-Signature得到完整请求
```json
curl --location --request GET 'https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token?app_key=bVZgAZOv1&app_signature=MzZlYTk0ODk4MWZlNjdiODNmNWU4YzViNzYxNGM5MTFlOGJkN2NjMzk0MTJkZGNhZGM0NzZhN2YxZDJmOTlkZA%3D%3D' \
--header 'Content-type: application/json;charset=utf-8' \
--header 'X-Api-ClientID: 200421' \
--header 'X-Api-Auth-Version: 2.0' \
--header 'X-Api-TimeStamp: 1670305063559' \
--header 'X-Api-Nonce: 4427456950' \
--header 'X-Api-SignHeaders: X-Api-TimeStamp,X-Api-Nonce' \
--header 'X-Api-Signature: OTFiZTliNDFiMjNkYTI3YzVhNzg4MDI4ZGU3MWY1ZTA5ZTk1NjVlNGM1YTI1ZjIxY2Y5YTA3ZGY2OGI1MGQ1MQ==' \
```
