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

查看文件状态 Cheeking the Status of your files

```bash
git status
```

`git add`是一个多用途命令 可以用它来跟踪新文件，暂存文件，等等。



跳过暂存区 Skipping the Staging Area
