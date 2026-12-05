# X-Api-Signature加密规则

官方文档 ID　`88a64277da6611edbfb253e5081eb1e3`

官方更新时间　2024-10-24 19:22（北京时间）

[金蝶开放平台原文](https://open.jdy.com/#/files/api/detail?index=3&categrayId=316e1f5bd9d711ed8e36c17691e84ff5&id=88a64277da6611edbfb253e5081eb1e3)

离线配图（按原文顺序）　[图1](../../assets/images/325494c5-91fa-11ef-be5b-e57c3ea49f09.jpg)

---

### 前置条件

- 请求接口必须确定请求的应用身份，如没有请先[**创建应用**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=eb5f1404d9dd11ed8e36016f0b230280)

- 开放平台提供6种常用语言的X-Api-Signature加密SDK，其他语言，请自行按照本文提供的加密规则加密处理。
- [**鉴权SDK下载及使用示例**](https://open.jdy.com/#/files/api/detail?id=4cf2d58de4cb11ed9ac3573b9f21fe30&noside=true)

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

![image.png](https://v7-oss.oss-cn-hangzhou.aliyuncs.com/jdyattachmentimage/10001/picture/banner/325494c5-91fa-11ef-be5b-e57c3ea49f09.jpg?Expires=1796832006&OSSAccessKeyId=LTAIS4GEFAHOaSdj&Signature=kh49HcubMBM9t%2B41RgapJHKokBI%3D)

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
