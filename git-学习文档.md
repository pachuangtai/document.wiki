## git学习文档
>### 一、应用
* #### 文件操作

    * 创建git仓库
        + 创建目录learnGit
        + cd learnGit
        + git init
    *  提交文件到仓库
        + 创建文件 vi text.txt
        + 添加到暂存区 git add text.txt
        + 提交暂存区内容到分支 git commit -m "备注"(-m 表示后面加备注)
    * 查看仓库状态
        + git status
    * 查看文件差异
        + git diff text.txt
    * 查看log
        + git log
        + 显示简介 git log --pretty=oneline
    * 回退上一版本（分支，不是暂存区）
        + git reset --hard HEAD^
    * 回退指定版本
        + git reset --hard 233(版本号，版本号可以只写前几位)
    * 查看操作log
        + git reflog
    * 复原文件（将文件回退到最近一次commit 或add的状态）
        + git checkout --readme.txt(注意--很重要)
    * push文件到仓库
        + git push -u origin master（第一次推送加-u,把本地库的内容推送到远程，用git push命令，实际上是把当前分支master推送到远程库origin）
        + git push origin master
        + git push origin dev (把dev本地分支推送到origin仓库)
    * 查看有权限可以抓取和推送的远程仓库地址
        + git remote -v
    * 取回远程主机某个分支的更新，再与本地的指   定分支合并。
        + git pull
        + 有时候需要手动建立追踪关系
        + $ git branch --set-upstream dev（将本地dev和远程origin的dev建立追踪关系） origin/dev
* #### 分支
    * 创建分支
        + git checkout -b dev（git checkout命令加上-b 表示创建并切换）
    * 切换分支
        + git checkout master
    * 查看当前分支
        + git branch
    * 查看所有分支
        + git branch -a
    * 合并分支
        + git merge dev（在其他分支下合并dev）
    * 删除分支
        + git branch -d dev
    *  强制删除分支（未合并的分支需强制删除）
        + git branch -D dev
    * bug分支
        + git stash 储藏未提交的工作现场
        + git stash list 查看储存的现场
        + git stash pop 恢复工作现场
        + git stash apply stash@{0}（git stash list中的数据）恢复指定的现场
* #### 标签    
    * 查看所有标签
        + git tag
    * 查看标签信息
        + git show v0.9
    * 创建标签
        + git tag v1.0
    * 创建带有说明的标签
        + $ git tag -a v0.1 -m "version 0.1 released" 3628164（-a指定标签名，-m指定说明文字）
    * 用私钥签名一个标签
        + $ git tag -s v0.2 -m "signed version 0.2 released" fec145a
        + 签名采用PGP签名，因此，必须先安装gpg（GnuPG），如果没有找到gpg，或者没有gpg密钥对，就会报错
    * 打版本到指定的commitid
        + git tag v1.0 56653
    * 删除本地标签
        + git tag -d v0.1
    * 推送某个标签到远程
        + git push origin v1.0
    * 一次性推送全部尚未推送到远程的本地标签
        + git push origin --tags
    * 删除远程标签
        + $ git tag -d v0.9（先删除本地标签）
        + $ git push origin :refs/tags/v0.9（远程删除）
>### 二、配置
* 关联远程仓库
    + git remote add origin git@github.com:michaelliao/learngit.git（远程库的名字就是origin，这是Git默认的叫法，也可以改成别的）
* 克隆一个本地库
    + git clone git@github.com:michaelliao/gitskills.git
* 创建远程origin的dev分支到本地
    + 当你从远程库clone时，默认情况下，你的小伙伴只能看到本地的master分支。
    + $ git branch
    + \* master
    + 现在你要在dev分支上开发，就必须创建远程origin的dev分支到本地，于是用这个命令创建本地dev分支：
    + $ git checkout -b dev origin/dev
* 配置别名 
    + git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"






