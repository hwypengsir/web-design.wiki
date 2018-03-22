<a href="http://hwy.local/wp/?p=3260">emmet安装与使用</a>
vim使用  .vimrc\_vimrc  
<pre lang="vim">
set nocompatible
source $VIMRUNTIME/mswin.vim
behave mswin
set nobackup
set noswapfile   
"不要备份文件
set encoding=cp936
set fileencodings=cp936
set fileencoding=cp936

set tabstop=4
set sts=4
set expandtab
set softtabstop=4
set shiftwidth=4
set number
set foldmethod=manual
set foldenable
"vim调用chrome
map  <F12> :exe '!"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" %:p' <CR>
map  <F11> :exe  '!"C:\Program Files (x86)\Mozilla Firefox\firefox.exe" %:p' <CR>

if has("win32")
    set fileencoding=chinese
else
    set fileencoding=utf-8
endif

set diffexpr=MyDiff()
function MyDiff()
  let opt = '-a --binary '
  if &diffopt =~ 'icase' | let opt = opt . '-i ' | endif
  if &diffopt =~ 'iwhite' | let opt = opt . '-b ' | endif
  let arg1 = v:fname_in
  if arg1 =~ ' ' | let arg1 = '"' . arg1 . '"' | endif
  let arg2 = v:fname_new
  if arg2 =~ ' ' | let arg2 = '"' . arg2 . '"' | endif
  let arg3 = v:fname_out
  if arg3 =~ ' ' | let arg3 = '"' . arg3 . '"' | endif
  let eq = ''
  if $VIMRUNTIME =~ ' '
    if &sh =~ '\<cmd'
      let cmd = '""' . $VIMRUNTIME . '\diff"'
      let eq = '"'
    else
      let cmd = substitute($VIMRUNTIME, ' ', '" ', '') . '\diff"'
    endif
  else
    let cmd = $VIMRUNTIME . '\diff'
  endif
  silent execute '!' . cmd . ' ' . opt . arg1 . ' ' . arg2 . ' > ' . arg3 . eq
endfunction

</pre>

模式
normal ,ex , insert , visual

窗口
vsplit
chdir  d:/tianya
w tianya.html 
vne  tianya.css
格式
set cc=1,5,9,13,17
set cc=

移动
代码块整体移动
<pre lang="vim">
2,100>>
2,100<<
</pre>

set number
ser nonumber
set fileencoding
set fileencoding=cp936

1,100fold


emmet使用
下载解压后，
在win中安装
下载vim对应的emmet，解压后的文件夹
<pre>
├── autoload
├── doc
├── emmet.vim.vimup
├── Makefile
├── plugin
├── README.mkd
├── TODO
├── TUTORIAL
└── unittest.vim
</pre>
将autoload ，doc , plugin 里面的所有文件，分别拷贝放在  vim中的文件夹中。

如何设置html模板？
1.设置环境变量 
d:/vim/vim80

2.设置模板文件
vi  d:/vim/vimfiles/html.skel
<pre lang="html">
<!DOCTYPE html>
<html lang="zh">
<!-- 这是彭sir的课堂作业   -->
<head>
    <meta charset="gbk">
    <link rel="stylesheet" type="text/css" href="" />
</head>
<body>
</pre>
3.设置_vimrc
<pre lang="vim">
au BufNewFile *.html 0r d:/vim/vimfiles/html.skel | let IndentStyle = "html"
</pre>
注意是  0r 不是or  

gvim  test.html将自动调出模板。          

设置竖线，进行对齐
set cursorcolumn=1，5，9，13，17，21
set cc=1，5，9，13，17，21
let g:indentLine_color_term = 239               //设置对齐线颜色


chdir
vsplit  test.css
set  cc=1,5,9,13