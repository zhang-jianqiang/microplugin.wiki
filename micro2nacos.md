## `go-micro`版本

* go-micro v2

## 示例代码

```
package main

import (
	"github.com/micro/go-micro/v2"
	log "github.com/micro/go-micro/v2/logger"
	"context"
	"github.com/nacos-group/nacos-sdk-go/common/constant"
	nacos "github.com/zhang-jianqiang/microplugin/micro2nacos"

	lesson "api/proto/lesson"
)

func main() {
        r := nacos.NewRegistry(func(opts *registry.Options) {
		opts.Addrs = []string{"127.0.0.1:8848"}
		opts.Context = context.WithValue(opts.Context, "clientConfig", constant.ClientConfig{
			NamespaceId: "xxxdasdfasd",
			LogDir:      "D:/logs/nacos",
			CacheDir:    "D:/logs/nacos",
			LogLevel:    "error",
		})
	})
	// New Service
	service := micro.NewService(
		micro.Name("go.micro.service.demo"),
		micro.Version("latest"),
		micro.Registry(r),
		micro.Address(":8081"),
	)

	// Initialise service
	service.Init()

	// Run service
	if err := service.Run(); err != nil {
		log.Fatal(err)
	}
}
```

## 原插件地址

```
go get github.com/micro/go-plugins/registry/nacos/v2
```
