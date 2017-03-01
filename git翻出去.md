1 设置翻墙的代理  
`git config --global http.proxy http://127.0.0.1:8087`  
（http://127.0.0.1:8087 为xxnet的默认翻墙代理地址）  

2 取消翻墙代理  
`git config --global --unset http.proxy` 
（这里可以取消git的翻墙代理）
  
3 查看当前git的配置  
`git config --list `  
  
4 ssl问题出现的话可以用  
`git config http.sslVerify "false"`

[vultr](http://www.vultr.com/?ref=7044846-3B)