## 整行模式，一行直上

如果你需要一个返回多次解析，你可以将RetBytes RetString等分开写，SendGet是最终执行模式

```go
get := new(Net.Get).New().Get("https://www.example.com",
		map[string]any{
			"query": "string",
		}, map[string]string{
			"user-agent": "userua",
		}, map[string]string{
			"cookie": "var",
		})

//如果是protobuf返回二进制等就使用
retbyte, err := get.SendGet().RetBytes()

//如果是string
retbyte, err := get.SendGet().RetString()

//如果是json
retbyte, err := get.SendGet().RetJson()

//如果想看下客户端的Cookie缓存
retbyte, err := get.SendGet().RetCookie()

```


## Builder构建器模式
```go
	get := new(Net.GetBuilder).New()
	get.SetUrl("https://www.example.com")
	get.SetQuery(map[string]any{
		"k": "v",
	})
	get.SetHeader(map[string]string{
		"user-agent": "ua",
	})
	get.SetCookies(map[string]string{
		"cookie": "var",
	})

//返回这里都一样
	retbyte, err := get.SendGet().RetBytes()
```