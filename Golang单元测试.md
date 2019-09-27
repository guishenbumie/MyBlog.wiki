&emsp;&emsp;官方提供了单元测试的testing包，非常方便，而且仅通过自带的工具就能方便的生成单元测试覆盖率的信息，并且能够生成可视化的html页面，很赞。


go test -v acc.go acc_test.go -test.run TestCheckLoginReq


go test -v -coverprofile=cover.out


go tool cover -html=cover.out -o coverage.html
