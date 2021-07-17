### 创建本地git仓库
`git init`
### 将文件添加到仓库
`git add .`        

`git add README.md`
### 创建本地仓库用户
`git config --global user.name “zach”` 
`git config --global user.email “zcxyibu@126.com”`
### 提交到本地仓库
`git commit -m "注释语句"`
### 本地仓库关联到github
`git remote add origin https://github.com/zcxyibu/Robot-Framework.git`
### 解除ssl验证
`git config --global http.sslVerify "false"`
### 上传github之前pull一下
`git pull origin master`
### 上传代码到GitHub远程仓库
`git push -u origin master`