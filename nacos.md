## `go-mciro`版本

* go micro v4

## 示例代码

```
package main

import (
	"github.com/nacos-group/nacos-sdk-go/common/constant"
	"github.com/zhang-jianqiang/microplugin/nacos"
	"go-micro.dev/v4"
)

var (
	service = "go-layout"
	version = "latest"
)

func main() {
	// Init registry
	r := nacos.NewRegistry(nacos.WithAddress([]string{
		"127.0.0.1:8848",
	}), nacos.WithClientConfig(constant.ClientConfig{
		NamespaceId: "2204843f-d11a-440f-ba15-00d33d3f2f91",
		LogLevel:    "error",
		CacheDir:    "/nacos",
	}))

	// Create service
	srv := micro.NewService(
		micro.Name(service),
		micro.Version(version),
		micro.Registry(r),
	)
	srv.Init()

	// Run service
	srv.Run()
}
```

## 原插件地址

```
go get github.com/asim/go-micro/plugins/registry/nacos/v4
```