# 仓库和Git

## 仓库
在 GitHub 中的仓库, 可以被视为受 Git 特殊管理, 装有若干个文件、文件夹的**目录**或**文件夹**.

## 分支
分支相当于仓库的版本. 比如仓库 repository 默认拥有 main 分支, 也就是仓库 repository 默认切换到 main 分支. 这个时候可以再创建一个新分支 new, 再把 main 分支下仓库 repository 的内容完整复制给 new 分支, 那么仓库 repository 切换到 main 分支时和仓库 repository 切换到 new 分支时仓库 repository 中的内容就是相同的, 但是由于所在分支不同, 它们各自发生的修改又是不干扰另一分支的. 

## 把仓库拉取到本地
“把仓库拉取到本地”, 简单来说就是：把 GitHub 上的仓库, **完整复制一份**（拉取）到**你自己电脑的硬盘**（本地）上. 已经把仓库拉取到本地后, 便可以操作本地仓库了, 在对本地仓库进行一系列操作后, 可以再让远程仓库（由它拉取的本地仓库）与本地仓库的内容保持同步.

当你执行后：
```bash
git clone http://github.com/XBMZ666/git_practice.git
```
Git 会做几件事：
1. 在电脑上新建一个名为 git_practice 的文件夹（与由链接找到的属于用户 XBMZ666 的名为 git_practice 的仓库同名）, 即本地仓库.
2. 把由链接找到的名为 git_practice 的仓库里的所有文件下载到 git_practice 里.
3. 把整个提交历史也带下来.
4. 自动把这个文件夹（本地仓库）和 GitHub 上的远程仓库关联起来, 并默认给远程仓库一个别名 origin.
5. 默认切换到 main 分支.

