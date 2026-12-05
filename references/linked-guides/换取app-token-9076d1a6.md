# 换取app-token

官方文档 ID　`9076d1a6da9d11ed8e36874bed64e0be`

官方更新时间　2025-12-15 10:02（北京时间）

[金蝶开放平台原文](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=9076d1a6da9d11ed8e36874bed64e0be&noside=true)

---

### 基本信息

- 用途说明：获取账套级别的token，为确保正常使用，请务必在[**实时接收授权**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=78574825da9d11ed8e36c1d0700f007b)时调用该接口。
- 请求方式：GET
- 请求链接：https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token
- 频率限制​：<font color="red">**同一参数调用频率限制为 ​每分钟2次，请勿频繁调用。**</font>
- ​app-token有效期​：成功获取的app-token 有效期为​24小时。


### 请求参数

#### headers参数

| 参数名称           | 参数示例                    | 是否必填 | 参数说明                                                     |
| ------------------ | --------------------------- | -------- | ------------------------------------------------------------ |
| Content-Type       | application/json            | true     | 固定传：application/json                                     |
| X-Api-ClientID     | 205022                      | true     | clientId，[**创建指引**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=eb5f1404d9dd11ed8e36016f0b230280) |
| X-Api-Auth-Version | 2.0                         | true     | 固定传:2.0                                                   |
| X-Api-TimeStamp    | 1655775240000               | true     | 当前时间毫秒时间戳，有效期为5min                             |
| X-Api-SignHeaders  | X-Api-TimeStamp,X-Api-Nonce | true     | 固定传：X-Api-TimeStamp,X-Api-Nonce                          |
| X-Api-Nonce        | 1655775240000               | true     | 随机正整数                                                   |
| X-Api-Signature    | xxx                         | true     | [**参考加密规则**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=b5c26557da9d11ed8e36f9799578d2e1) |

#### params参数

| 参数名称      | 类型   | 是否必选 | 最大长度 | 说明                                                         |
| ------------- | ------ | -------- | -------- | ------------------------------------------------------------ |
| uid           | String | false    | 10       | 云账户用户id，不传时默认返回授权创建app_key的账套管理员的token，传了uid后即返回对应指定金蝶云账户用户的token（需要与管理员同认证企业），[**用户信息列表接口**](https://open.jdy.com/#/files/api/detail?index=2&categrayId=3cc8ee9a663e11eda5c84b5d383a2b93&id=9e8db910712511eda0b3fdf2a45da973) |
| app_key       | String | true     | 8        | [**获取appKey**](https://open.jdy.com/#/files/api/detail?index=3&categrayId=5403e0fd6a5811eda819b759130d6d33&id=9d5e184dd9de11ed8e3697d4973ff91a) |
| app_signature | String | true     | 88       | 通过appSecret对app_key进行HamcSHA256加密</br>以16进制输出，再进行Base64加密。例：app_key=abc，appSecret=abc123，则app_signature=ZDljMTI3NGIyNTE1MTRkYzlkNjc1MDNhYjUzMzgzNWMyY2M4YTdjMzdmNmM3YTVlNDkxMTkzNjdiOTFjNzUyZQ== |

#### 请求示例

```json
curl --location --request GET 'https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token?app_key=abc&app_signature=ZDljMTI3NGIyNTE1MTRkYzlkNjc1MDNhYjUzMzgzNWMyY2M4YTdjMzdmNmM3YTVlNDkxMTkzNjdiOTFjNzUyZQ%3D%3D 
--header 'X-Api-ClientID: xxx 
--header 'X-Api-Auth-Version: 2.0 
--header 'X-Api-TimeStamp: 1655775240000' 
--header 'X-Api-Nonce: 1655775240000' 
--header 'X-Api-SignHeaders: X-Api-TimeStamp,X-Api-Nonce' 
--header 'X-Api-Signature: xxx' 
```

### 响应参数

| 参数名称    | 类型   | 是否必返回 | 说明         |
| ----------- | ------ | ---------- | ------------ |
| errcode     | int    | true       | 接口返回码   |
| description | String | true       | 接口返回信息 |
| data        | object | true       | 返回数据     |

data

| 参数名称  | 类型   | 是否必返回 | 说明                |
| --------- | ------ | ---------- | ------------------- |
| uid       | int    | true       | 用户id              |
| app-token | object | false      | 用于调用星辰接口，有效期为24小时 |
| access_token | object | false   | 该字段用于KIS私有云接口调用，星辰API无需关注 |


#### 响应示例

```json
{
    "errcode": 0,
    "description": "成功",
    "data": {
        "uid": 700xxx,
		"app-token": "1643270xxxx"
		"access_token":"23kdsfjfxxxx"
    }
}
```

### 返回码

[**公共返回码**](https://open.jdy.com/#/files/api/detail?index=2&categrayId=1f51c576013945e2af68ef15d4245a48&id=d4e164ddf79d11ec9075f7042e000be1)

#### 业务返回码

| 错误码     | 错误描述                        | 解决方案                                                     |
| ---------- | ------------------------------- | ------------------------------------------------------------ |
| 2000002000 | 系统错误,请到开发者社区提单反馈 | [**开发者社区**](https://vip.kingdee.com/developer?productLineId=29) |
| 1030002006 | 授权密钥校验失败，请获取最新密钥加密 | [**主动获取授权**](https://open.jdy.com/#/files/api/detail?index=4&categrayId=5403e0fd6a5811eda819b759130d6d33&id=801d558dda9d11edbfb2d572de04f9ce)更新 appSecret 重新加密请求 |
