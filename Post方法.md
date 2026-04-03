
```go
	get := new(Net.PostBuilder).New()
	get.SetUrl(url_stats)
	get.SetHeader(map[string]string{
		"ver": "4.1.0",
	})
	get.SetPostData(map[string]any{
		"aa": 28,
	})
	retbyte, err := get.SendUrlXEncode().RetBytes()
```