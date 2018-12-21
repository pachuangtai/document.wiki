## git

+ #### git push

  1. git add . //把所有新增文件增加到
  2. git commit -m ''miaoshu"
  3. git push

+ #### git tag

  1. git tag // 查看tag 
  2. git tag -a pre-release.180125.05 -m "test"  // -a 名称 -m 描述
  3. git tag
  4. git push origin pre-release.180125.05

+ #### git branch

  1. git branch
  2. git branch -r 查看远程分支
  3. git checkout -b pre-release orgin/pre-release // 创建并切换分支
  4. Checkout master //切换到本地已有分支

+ #### git merge

  1. git checkout master
  2. git merge --no-ff pre-release //把 pre-release 的修改合并到master

+ #### git status

+ #### git cherry-pick
+ #### other
  1. git remote -v 查看远程仓库地址
  2. git log -p 显示详情
  3. git push origin :pre-release 删除远程分支 
+ #### git cherry-pick
  1. git checkout old_branch // 把其他分支的38361a68(commit id)合并到old_branch
  2. git cherry-pick 38361a68 

+ #### git reset
  1. git reset --hard 233(版本号，版本号可以只写前几位) 回退到指定版本
  2. git reset --hard HEAD^ 回退上一版本
  3. git reset --soft HEAD~1 撤销1次提交操作 不删除本地代码


