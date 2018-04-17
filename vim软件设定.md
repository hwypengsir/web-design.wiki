下载git    
https://github-production-release-asset-2e65be.s3.amazonaws.com/23216272/d3b74700-1641-11e8-90a8-75ae58b88669?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20180417%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20180417T021201Z&X-Amz-Expires=300&X-Amz-Signature=c220d4a339e2e0fd3eb7c802ff8ab2a8c33f54c4402e406cf7b90afc2361d5f1&X-Amz-SignedHeaders=host&actor_id=512610&response-content-disposition=attachment%3B%20filename%3DGit-2.16.2-32-bit.exe&response-content-type=application%2Foctet-stream
    
安装vim后，下载 vim 的插件 pathogen；    
到 pathogen 的下载网页：http://www.vim.org/scripts/script.php?script_id=2332 ，下载pathogen.zip，下载后解压，提取出压缩包中的 pathogen.vim ，放到目录  \Vim\vim80\autoload 下面。    
用任意一种文本编辑器打开 \Vim\_vimrc 文件，在开头添加以下一行内容：   
execute pathogen#infect()    
保存 _vimrc 文件并退出编辑。
用 Git 下载并安装其他 vim 插件。
在目录 Vim\vimfiles 下面创建一个名为 bundle 的子目录。
到网站：http://vim-scripts.org/vim/scripts.html 上去找要下载的插件，比如要下载名为 EditPlus 的配色方案，在链接上单击鼠标右键，选择“复制快捷方式”，如下图所示：

cd  vim\vimfiles\bundle
git clone 目标插件的网址。