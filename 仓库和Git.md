# 仓库和Git

## 仓库
在 GitHub 中的仓库, 可以被视为受 Git 特殊管理, 装有若干个文件、文件夹的**目录**或**文件夹**. 

相比于普通文件夹, Git 仓库中拥有 .git 隐藏目录, 用于记录这个仓库的版本历史. .git 中存了提交历史（所有 commit 、提交号, 如1db2914）、分支指针（仓库的各个分支分别指向哪个提交）、暂存区（`git add`后的内容放在这里）

一个提交对应的是“整个项目在某一刻的一份完整快照”, 同时记录它相对上个提交改了什么内容. 简而言之：一个提交对应一份内容和一些改动

## 分支
比如仓库 repository 默认拥有 main 分支, 也就是仓库 repository 默认切换到 main 分支. 这个时候可以再创建一个新分支 new, 再把 main 分支下仓库 repository 的内容完整复制给 new 分支, 那么仓库 repository 切换到 main 分支时和仓库 repository 切换到 new 分支时仓库 repository 中的内容就是相同的, 但是由于所在分支不同, 它们各自发生的修改又是不干扰另一分支的. 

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

## 本地仓库建立分支
`git branch 分支名`+`git switch 分支名`相当于`git switch -c 分支名`, 作用是创建并切换到某个分支. 

刚刚在本地创建分支后, GitHub 上还没有这个分支, 需要手动推送：`git push -u origin 分支名`.

比如先后执行：`git switch -c dev`和`git push -u origin dev`. 这里的 -u 表示把本地仓库的分支 dev 和远程的 origin/dev 绑定起来. 执行后, GitHub 上就会出现 dev 分支, 和本地同步, 以后想把本地的 dev 分支推送到 GitHub, 由于已经建立了跟踪关系, 所以执行`git push origin dev`或直接执行`git push`即可.


## 合并分支
`git fetch`把远程仓库的最新内容拉到 .git 里, 相当于克隆了远程仓库的分支. `git merge`把 .git 里的克隆分支合并到本地分支, 并自动生成一个提交.

```bash
git fetch
git merge origin/main
```
`git fetch`把远程仓库的最新内容拉到 .git 里, `git merge origin/main`把 .git 里的克隆分支 origin/main 合并进当前所在的本地分支, 并自动生成一个提交. 

合并后, 本地分支更新, 若想让远程仓库的分支和本地分支同步, 那么还需要手动`git push`推送.
