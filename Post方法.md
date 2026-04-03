## PostBuilder构建器模式
```go
	post := new(Net.PostBuilder).New()
	post.SetUrl("https://www.xxx.com/api")
	post.SetHeader(map[string]string{
		"ver": "4.1.0",
	})
	post.SetPostData(map[string]any{
		"aa": 28,
	})
	retbyte, err := post.SendUrlXEncode().RetBytes()

//如果是protobuf返回二进制等就使用
retbyte, err := post.SendGet().RetBytes()

//如果是string
retbyte, err := post.SendGet().RetString()

//如果是json
retbyte, err := post.SendGet().RetJson()

//如果想看下客户端的Cookie缓存
retbyte, err := post.SendGet().RetCookie()

```