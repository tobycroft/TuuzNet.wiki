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
retbyte, err := post.SendUrlXEncode().RetBytes()

//如果是string
retbyte, err := post.SendFormData().RetString()

//如果是json
retbyte, err := post.SendJson().RetJson()

//Post还支持RPC
retbyte, err := post.SendRPC("用户名","密码").RetCookie()

```

## 单行模式
```go
	curl := new(Net.Post).New()
	post, err := curl.PostFormData("https://test.com/api",
		map[string]any{
			"query": "string",
		},
		map[string]string{
			"post": "formdata",
		},
		map[string]string{
			"header": "ua",
		},
		map[string]string{
			"cookie": "val",
		},
	)

//除了Formdata还有PostUrlXEncode等等模式

```