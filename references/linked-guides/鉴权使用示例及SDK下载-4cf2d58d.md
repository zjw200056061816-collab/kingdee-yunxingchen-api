# 鉴权使用示例及SDK下载

官方文档 ID　`4cf2d58de4cb11ed9ac3573b9f21fe30`

官方更新时间　2026-10-22 13:49（北京时间）

[金蝶开放平台原文](https://open.jdy.com/#/files/api/detail?id=4cf2d58de4cb11ed9ac3573b9f21fe30&noside=true)

---

#### java使用示例

  - [**点击下载java鉴权SDK**](https://open.jdy.com/admin/api/download?path=MzA0)

   ```java
   @Test
    public void test() throws Exception {
        ApigwConfig config = new ApigwConfig();
        //设置client_id
        config.setClientID("clientId参数");
        //设置client_secret
        config.setClientSecret("clientSecret参数");
        ApigwClient apigwClient = ApigwClient.getInstance();
        //初始化API网关客户端
        apigwClient.init(config);
        ApiRequest request = new ApiRequest(HttpMethod.GET, "api.kingdee.com","/jdyconnector/app_management/kingdee_auth_token");
        Map<String, String> map = new HashMap<>();
        map.put("app_key", "app_key参数");
        map.put("app_signature", "app_signature参数");
        request.setQuerys(map);
        request.setBodyJson(JSONObject.toJSONString("").getBytes());
        ApiResult result = ApigwClient.getInstance().send(request);
    }
   ```




#### python使用示例

  - [**点击下载python鉴权SDK**](https://open.jdy.com/admin/api/download?path=MzA3)

  ```python
  from apigwclient import config
  from apigwclient.client import HTTPClient
  from apigwclient.utils import log
  from testcase.demo_data import DemoUrlList
  # 初始化客户端
  client = HTTPClient(clientId=config.clientId, clientSecret=config.clientSecret)
  
  # 格式化请求
  rs = client.format_requests(DemoUrlList)
  
  # 发起请求
  responses = client.map_request(rs)
  
  # 查看返回结果
  for i in responses:
      log.info(f'{i.request.method}, {i.url},{ i.json()}')

  # get
  {
      'method': 'get',
      'host': 'https://api.kingdee.com',
      'path': '/jdyconnector/app_management/kingdee_auth_token',
      'params': {
          "app_key":"app_key参数",
          "app_signature":"app_signature参数"
      },
      'headers': {
          'X-Api-Nonce': '2037025251',
          'X-Api-TimeStamp': '1672282458070'
      }
  }
  
  # 其他请求类型等、上传文件等，参考DemoUrlList
  ```


#### node.js使用示例

  - [**点击下载nodejs鉴权SDK**](https://open.jdy.com/admin/api/download?path=MzA5)

  ```js
  let { ApigwClient } = require('./dist/index')
  // import {xwSKD} from './dist/index'
  let requestSDK = new ApigwClient('clientId参数', 'clientSecret参数')
  requestSDK.request({
      url: 'https://api.kingdee.com/jdyconnector/app_management/kingdee_auth_token', method: 'get', params: {
          app_key: 'appKey参数',
          app_signature: 'appSignature参数'
      }
  }).then(response => {
      console.log(response.status);
      console.log(response.data.data);
  }).catch(e => {
      console.log(e.response.data)
  })
  ```

#### go使用示例

  - [**点击下载go鉴权SDK**](https://open.jdy.com/admin/api/download?path=MzA1)

  ```go
   package test
   
   import (
       "apigwclient-go-sdk/client"
       "apigwclient-go-sdk/config"
       "apigwclient-go-sdk/model"
       "apigwclient-go-sdk/util"
       "bytes"
       "crypto/tls"
       "fmt"
       "io"
       "mime/multipart"
       "net"
       "net/http"
       "os"
       "testing"
       "time"
   )

   // 根据配置构建http client的transport
   func TestApiGwConfig(t *testing.T) {
       gwConfig := buildApiGwConfig()
       fmt.Println(gwConfig.ClientTimeOut.String())
   }

   func buildApiGwConfig() *config.ApiGwConfig {
       gwConfig := &config.ApiGwConfig{
           ClientId:              getClientId(),
           ClientSecret:          getClientSecret(),
           ClientTimeOut:         3 * time.Second,
           DialTimeout:           15 * time.Second,
           DialKeepAlive:         15 * time.Second,
           MaxIdleConns:          100,
           IdleConnTimeout:       30 * time.Second,
           TLSHandshakeTimeout:   10 * time.Second,
           ExpectContinueTimeout: 1 * time.Second,
           DisableKeepAlives:     true,
       }
       return gwConfig
   }

   func getClientId() string {
       return "clientId"
   }
   
   func getClientSecret() string {
       return "clientSecret"
   }
   
   func TestApiGwSendRequestByQuery(t *testing.T) {
       gwClient := client.InitApiGwClientByCustomer(buildApiGwConfig(), buildTransport())
       gwRequest := &model.ApiGwRequest{Host: getHost(), Path: "/jdyconnector/app_management/kingdee_auth_token", Method: "GET", ContentType: "application/json; charset=utf-8"}
       appKey := "appKey"
       appSignature := "appSignature"
       query := make(map[string]string, 0)
       query["app_key"] = appKey
       query["app_signature"] = appSignature
       gwRequest.Query = query
       response, err := gwClient.SyncSend(gwRequest)
       if err != nil {
           fmt.Println(err)
           return
       }
       fmt.Println(response.StatusCode)
       fmt.Println(string(response.Body))
   }
  ```

  