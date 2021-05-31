[Linux命令大全（手册）](https://www.linuxcool.com/)

https://www.runoob.com/linux/linux-comm-awk.html

awk结合sort用

举例：原始文件logs中按照,分割，取第三个和第第四个，去重且按照计数的降序排列

`awk -F, '{print $3,$4}' logs.txt|sort|uniq -c|sort -rn`

`awk -F, '{printf "aid=%s, uid=%s\n",$3,$4}' logs.txt|sort|uniq -c|sort -rn`