&emsp;&emsp;线上的服务，排查问题，可以通过打日志，但是有时候不能通过打日志解决（比如服务不能再变更上线等情况），通过在服务端抓包也是一种解决方案，tcpdump，这个指令需要使用root权限来执行，常用的`tcpdump -nn -A -s0 -v port 6789`这种，表示监听访问端口6789的网络请求，且输出执行的过程；还有常用的是将抓包信息输出到文件中，比如`tcpdump port 6789 -w test.pac`，然后从线上的机器上把test.pac文件下载下来，然后通过wireshark软件进行解析，wireshark这个软件也比较实用。

[tcpdump命令](https://www.linuxcool.com/tcpdump)

[Linux基础：用tcpdump抓包](https://www.cnblogs.com/chyingp/p/linux-command-tcpdump.html)

[wireshark抓包新手使用教程](https://www.cnblogs.com/linyfeng/p/9496126.html)(这个文章比较赞，通过使用wireshark，把tcp连接的三次握手、四次挥手都通过实际抓包的过程讲了下，理解更深)