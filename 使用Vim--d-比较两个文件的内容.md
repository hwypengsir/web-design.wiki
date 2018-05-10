1. 使用vim的比较模式打开两个文件：
vim -d file1 file2
或
vimdiff file1 file2
window中需要设置环境变量   C:\Program Files (x86)\Vim\vim80  
   
2. 如果已经打开了文件file1，再打开另一个文件file2进行比较：
:vert diffsplit file2
如果没有用vert命令，diffsplit则会分上下两个窗口。