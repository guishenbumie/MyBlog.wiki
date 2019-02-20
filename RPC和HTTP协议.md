1. 什么是RPC

&emsp;&emsp;RPC的全称是Remote Procedure Call，是一种进程间通信方式，它允许程序调用另一个地址空间的过程或者函数，通常是共享网络的另一台机器上的过程或函数，不用程序员显示的编码这个远程调用的细节，也就是说使用RPC时，程序员无论调用本地还是远程的函数，本质上编写的调用代码基本相同。

&emsp;&emsp;当用户发起远程调用时，首先经过User-stub对参数进行打包处理，然后使用socket将其发送给远程server，远程server收到协议后，将参数反序列化，调用本地的方法，最后将参数再返回给调用的用户。

&emsp;&emsp;常用的RPC框架比如Facebook开源的thrift框架，Google开源的Protobuf框架。

2. RPC与HTTP的区别

&emsp;&emsp;RPC是基于TCP/IP协议的，HTTP服务主要是基于HTTP协议的。

&emsp;&emsp;对比：

|服务|优点|缺点|适用场景|
|:------|:------|:------|:------|
|RPC|的|的|的|
|HTTP|的|的|的|