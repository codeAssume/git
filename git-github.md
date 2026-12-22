---
git 工具的介绍，用法和相关命令。
---

**<span style="color:#ed7b2f">[git](https://git-scm.com/)</span>** 分布式版本控制系统

## 本地版本控制系统

```mermaid
flowchart LR
    A["工作区<br/>Working Directory"]
    B["暂存区<br/>Staging<br>Area"]
    C["本地仓库<br/>.git directory<br>(Repository)"]

    A -->|git add| B
    B -->|git commit| C
```

检查配置信息

```shell
git config --list
```

你的工作目录下的每个文件都不外乎这<u>两种状态</u>：**<u><span style="color:#e64340">已跟踪 </span></u>** 或 **<u><span style="color:#e64340">未跟踪</span></u>**。

<img title="" src="https://git-scm.com/book/zh/v2/images/lifecycle.png" alt="" width="625" data-align="inline" />

**查看文件状态 Cheeking the Status of your files**

```shell
git status
```

`git add`是一个多用途命令 可以用它来跟踪新文件，暂存文件，等等。

`.gitignore` 忽略文件

**提交更新**

```shell
git commit -m "第一次提交"
```

**跳过暂存区 Skipping the Staging Area**

`git commit -a` git 会自动把已经追踪过的文件暂存起来一并提交, 从而跳过`git add`步骤

```shell
git commit -a -m "第二次提交"
```

**移除文件** （确切地说，是从暂存区域移除）

```shell
git rm README.md
```

**查看提交历史**

```shell
git log
```

**撤销操作**

```shell
git add test.md
git commit --amend -m "第二次提交 覆盖"
```

**取消暂存文件**

```shell
git reset HEAD test.md
git restore --staged test.md 建议使用这个命令
```

**撤销对文件的修改** 只清除已修改文件

```shell
git restore test.md
```

**远程仓库的使用**

```shell
git remote
```

**添加远程仓库**

```shell
git remote add <shortname> <url> 
```

shortname 是指定短写的 url 代指

**推送到远程仓库**

```shell
git push <remote> <branch>
```

**版本回滚**

```shell
# --hard 会丢弃目标 Commit 之后的本地提交，以及受影响文件中的未提交修改。执行前建议先备份。
git reset --hard b234567 
```

**从远程仓库拉取到本地仓库**

```shell
git pull <remote> <branch>
```
