#用git把文件上传到github指定文件夹内
  

## 1：创建git文件夹：
1.1: 新建一个文件夹名为test  
  
1.2：打开powershell  
<div align=center><img width="300" height="300" src="https://github.com/soulomoon/learngit/blob/master/IMG_3848.JPG"/></div>

  
1.3：获取test文件夹完整的路径  
<div align=center><img width="300" height="300" src="https://github.com/soulomoon/learngit/blob/master/IMG_3849.JPG"/></div>
  
1.4：在powershell 输入cd+文件夹路径进入该文件夹：  
`>cd ‪C:\Users\fwy99\Desktop\test`  
  
1.5: 初始化git文件夹,同样是powershell，  
`>git init`  
  
<div align=center><img width="300" height="300" src="https://github.com/soulomoon/learngit/blob/master/IMG_3850.JPG"/></div>
1.6：完成，此时你获得了一个有git的文件夹，此时git会自动追踪文件夹内变化（以后详细了解）
  
  
## 2：用git创建文件并保存状态  
2.1：在文件夹内创建一个文件(you can get it done, no matter how you create the file)：  
`>ni file.txt`  
  
2.2：确认git对文件夹内所有新建文件的追踪：  
`>git add -A`  
  
2.3：保存git确认后的状态（git传输的是状态的变化）：  
`>git commit -m "what ever you like"`
  

## 3：上传到github
3.1：此时尝试直接推送：`git push`,会出现如下提示，去指定github的repo的地址  
  
3.2：找到之前创建的git的repo，找到自己repo对应的https地址：`https://github.com/soulomoon/test.git`，按照这个提示`git remote add <name> <url>`，
输入：  
`>git remote add origin https://github.com/soulomoon/test.git`  
回车，远程地址设置成功。  
  
3.3：此时继续`>git push`，继续提示错误，按照这个提示`git push --set-upstream origin master`，
把ps:  
`>git push --set-upstream origin master`  
这个时候你的远程repo自动跟自己本地的test文件夹关联起来，以repo为源头。
并且同时已经完成第一次git push.
  

## 4：日后使用 
经过第一次push后，步骤就会得到简化。
例如假如文件夹内文件有修改或者增删按照下面：  
4.1：追踪所有新变化：
`>git add -A`
  
4.2: 确认所有的变化：  
`>git commit -m "abc"`
  
4.3: 推送到远程repo：
`>git push`

好了， 你拥有了一个新网盘——！——///

[GitHub](https://github.com/)

