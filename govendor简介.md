&emsp;&emsp;go官方的包依赖管理工具是dep，但是dep的速度太慢了，不太好用，所有陆续出了几个第三方的依赖管理工具，比如govendor、glide等，这里介绍下govendor，它将项目依赖的外部包都拷贝到项目根目录的vendor目录中，类似java的lib目录，并通过vendor.json文件记录依赖包的版本等信息，关于使用：

1. 首先需要获取govendor，通过`go get -u -v github.com/kardianos/govendor`方式将依赖包下载到GOPATH的路径下。

2. 进入项目的根目录，`govendor init`初始化。

3. 进入vendor目录，`govendor add +external`，将GOPATH中本工程使用到的依赖包自动移动到vendor目录中。

4. `govendor list`可以查看当前项目使用的包的详情列表。

5. `govendor fetch github.com/gin-gonic/gin`从线上远端库添加或更新最新的依赖包。

