# 第二周 Git 学习笔记

## 核心概念
- 工作区：正在编辑的文件夹
- 暂存区：git add 后的临时存放区
- 本地仓库：git commit 后保存在本地的版本
- 远程仓库：GitHub 上的服务器版本

## 常用命令
- `git clone 地址`：下载远程仓库
- `git add 文件名`：添加到暂存区
- `git commit -m "说明"`：提交到本地仓库
- `git push`：推送到远程仓库
- `git pull`：拉取远程更新
- `git branch`：查看分支
- `git checkout -b 分支名`：创建并切换分支
- `git merge 分支名`：合并分支
- `git status`：查看状态
- `git log`：查看提交历史
- `.gitignore`：忽略不需要版本控制的文件