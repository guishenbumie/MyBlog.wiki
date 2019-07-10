git add .

git commit -m "提交代码"

git pull --rebase

此时如果发生冲突，需要手动去解决冲突

然后git add 冲突文件路径

git rebase --continue

然后就可以push了