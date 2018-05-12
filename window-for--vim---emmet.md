windows+vim+emmet
Download vim and gir for windows ,then install them.   
1.    Install  vim in "C:\Program Files\Vim\".     
2.    Download  git for windows from the url.  
     
 [git for windows][1]  

Opne git for windows as administrator.  
 
3.    cd  "C:\Program Files\Vim\vim80\autoload"  
4.    git clone https://github.com/tpope/vim-pathogen  

Add three lines in _vimrc.   

    execute  pathogen#infect ()
    syntax on
    filetype plugin indent on 
5.    cd  "C:\Program Files\Vim\vimfiles"  
6.    mmkdir bundle
7.    cd bundle
8.    git clone  https://github.com/mattn/emmet-vim/


  [1]: https://github-production-release-asset-2e65be.s3.amazonaws.com/23216272/5eb29fba-374b-11e8-9104-5d155a1b367b?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20180411%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20180411T235254Z&X-Amz-Expires=300&X-Amz-Signature=2f40943e74e0bfd6ffd2c46ef815ab95eae34963ef17cbe2f7cb8e88626b13f1&X-Amz-SignedHeaders=host&actor_id=512610&response-content-disposition=attachment%3B%20filename%3DGit-2.17.0-32-bit.exe&response-content-type=application%2Foctet-stream
