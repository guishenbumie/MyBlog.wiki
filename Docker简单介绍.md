&emsp;&emsp;从2013年Docker诞生到现在，Docker的热度一直没有衰减，并且有越来越多的公司将Docker应用于自己的业务中，尤其是使用了微服务架构的公司，Docker+微服务基本上是标配了，有必要对Docker进行一下学习了解了。
1. Docker是一个应用容器平台，Docker将应用程序与该程序的依赖，打包在一个文件里面，运行该文件，会产生一个虚拟容器，程序在这个容器里运行，就像在真实的物理机上运行一样。
2. Docker的优势主要是启动速度快、需要的资源少、更轻量级。对比于传统虚拟机特性的优势如下图：
![](https://yeasy.gitbooks.io/docker_practice/introduction/_images/virtualization.png)
![](https://yeasy.gitbooks.io/docker_practice/introduction/_images/docker.png)

|特性|容器|虚拟机|
|:-----|:-----|:-----|
|启动|秒级|分钟级|
|硬盘使用|一般为MB|一般为GB|
|性能|接近原生|弱于原生|
|系统支持量|单机支持上千个容器|一般几十个|

3. Docker中有三个基本的概念：
* Image（镜像）

&emsp;&emsp;镜像是一个特殊的文件系统，除了提供容器运行时所需的程序、库、资源、配置等文件外，还包含了一些为运行时准备的一些配置参数（如匿名卷、环境变量、用户等）。镜像不包含任何动态数据，其内容在构建之后也不会被改变。

* Container（容器）

&emsp;&emsp;镜像和容器的关系，就像是面向对象程序设计中的类和实例一样，镜像是静态的定义，容器是镜像运行时的实体。容器可以被创建、启动、停止、删除、暂停等。

&emsp;&emsp;容器的实质是进程，但与直接在宿主执行的进程不同，容器进程运行于属于自己的独立的命名空间。因此容器可以拥有自己的root文件系统、自己的网络配置、自己的进程空间，甚至自己的用户ID空间。容器内的进程是运行在一个隔离的环境里，使用起来，就好像是在一个独立于宿主的系统下操作一样。这种特性使得容器封装的应用比直接在宿主运行更加安全。

* Repository（仓库）

&emsp;&emsp;一个Registry中可以包含多个仓库，每个仓库可以包含多个标签，每个标签对应一个镜像。

&emsp;&emsp;通常，一个仓库会包含同一个软件不同版本的镜像，而标签就常用于对应该软件的各个版本。我们可以通过<仓库名>:<标签>的格式来指定具体是这个软件哪个版本的镜像。

4. Docker使用客户端-服务器(C/S)架构模式，使用远程API来管理和创建Docker容器。
![](http://www.runoob.com/wp-content/uploads/2016/04/576507-docker1.png)

|Docker项|说明|
|:-----|:-----|
|Docker镜像(Images)|Docker镜像是用于创建Docker容器的模板|
|Docker容器(Container)|容器是独立运行的一个或一组应用|
|Docker客户端(Client)|Docker客户端通过命令行或者其他工具使用Docker API (https://docs.docker.com/reference/api/docker_remote_api) 与Docker的守护进程通信|
|Docker主机(Host)|一个物理或者虚拟的机器用于执行 Docker 守护进程和容器|
|Docker仓库(Registry)|Docker仓库用来保存镜像，可以理解为代码控制中的代码仓库。Docker Hub(https://hub.docker.com) 提供了庞大的镜像集合供使用|
|Docker Machine|Docker Machine是一个简化Docker安装的命令行工具，通过一个简单的命令行即可在相应的平台上安装Docker，比如VirtualBox、 Digital Ocean、Microsoft Azure|

&emsp;&emsp;个人感觉Docker最吸引我的优势在于两点：
部署到机器上时，不用再redis、mysql、java各种一个一个去安装部署了，只要提前将程序打包成一个镜像，直接运行镜像就可以了。
需要大流量时，不用再部署几十、甚至几百台服务器了，需要多少服务就跑多少容器就可以了。