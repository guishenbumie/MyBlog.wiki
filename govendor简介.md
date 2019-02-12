&emsp;&emsp;go官方的包依赖管理工具是dep，但是dep的速度太慢了，不太好用，所有陆续出了几个第三方的依赖管理工具，比如govendor、glide等，这里介绍下govendor，它将项目依赖的外部包都拷贝到项目根目录的vendor目录中，类似java的lib目录，并通过vendor.json文件记录依赖包的版本等信息，关于使用：

1. 首先需要获取govendor，通过`go get -u -v github.com/kardianos/govendor`方式将依赖包下载到GOPATH的路径下。

2. 进入项目的根目录，`govendor init`初始化。

3. 进入vendor目录，`govendor add +external`，将GOPATH中本工程使用到的依赖包自动移动到vendor目录中。

4. `govendor list`可以查看当前项目使用的包的详情列表。

5. `govendor fetch github.com/gin-gonic/gin`从线上远端库添加或更新最新的依赖包。

* 状态说明

|状态|缩写|说明|
|:-----|:-----|:-----|
|+local|l|本地包，即项目自身的包组织|
|+external|e|外部包，即被$GOPATH管理，但不在vendor目录下|
|+vendor|v|已被govendor管理，即在vendor目录下|
|+std|s|标准库中的包|
|+unused|u|未使用的包，即包在vendor目录下，但项目并没有用到|
|+missing|m|代码引用了依赖包，但该包并没有找到|
|+program|p|主程序包，意味着可以编译为执行文件|
|+outside||外部包和缺失的包|
|+all||所有的包|

* 操作说明

|操作|说明|
|:-----|:-----|
|init|创建vendor文件夹和vendor.json文件|
|list|列出已经存在的依赖包|
|add|从$GOPATH中添加依赖包，会加到vendor.json|
|update|从$GOPATH升级依赖包|
|remove|从vendor文件夹删除依赖|
|status|列出本地丢失的、过期的和修改的包|
|fetch|从远端库添加或者更新vendor文件中的依赖包|
|sync|本地存在vendor.json时候拉取依赖包，匹配所记录的版本|
|get|相当于`go get`|