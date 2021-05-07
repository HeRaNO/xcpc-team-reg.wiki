## 请求 | Request

所有的请求均为 JSON 格式。  
All requests should be formatted in JSON.

具体格式需参照 API 内定义。  
The specific formats need to refer to the definition in the API Part.

## 响应 | Response

``` go
type Respond struct {
	Code  int             `json:"code"`
	Msg   string          `json:"msg"`
	Data  []interface{}{} `json:"data"`
	Total *int            `json:"total",omitempty`
}
```

其中：
- `code`：请求状态码，参考 错误码 | Error Code 一节



## 错误码 | Error Code
