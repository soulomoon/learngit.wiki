查看当前的remote 名称和地址：  
`>git remote -v`  
重新设置remote 对应名称的地址：  
`>git remote set-url origin https://new.url.here`  
删除remote：  
`>git remote remove origin`（origin是那个remote的名称）  
增加remote：  
`>git remote add origin https://new.url.here`  

设置某个remote作为upstream  
先拉取所有分支：  
`>git fetch --all`  
然后列出来：  
`>git branch -a `  
追踪其中一个：  
`>git branch -u upstream/foo`