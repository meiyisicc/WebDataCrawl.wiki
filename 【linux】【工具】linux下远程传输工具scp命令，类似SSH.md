# 问题
如何在多台linux服务器之间传输文件？

# 传统做法
先下载对应的文件到本地，然后再通过SFTP工具传输到对应的linux服务器上。

# 使用scp工具
scp工具既可以在linux上运行，也可以在windows上运行。均是命令行模式。

使用scp工具可以直接在linux服务器之间传输文件，而不用先下载到本地。一条命令可以节省大量的时间。

对于scp的用法看下边这篇文章：https://www.cnblogs.com/likui360/p/6011769.html