1. 使用vim的比较模式打开两个文件：
vim -d file1 file2
或
vimdiff file1 file2
window中需要设置环境变量   C:\Program Files (x86)\Vim\vim80  
   
2. 如果已经打开了文件file1，再打开另一个文件file2进行比较：
:vert diffsplit file2
如果没有用vert命令，diffsplit则会分上下两个窗口。

3. 如果已经用split方式打开了两个文件file1，file2，又想比较两文件的不同。
分别在两个窗口里面输入命令：
:diffthis

4. 如果更改了某个窗口的内容，vim又没有自动更新diff检查，可以使用如下命令更新：
:diffupdate

https://blog.csdn.net/clevercode/article/details/51361617