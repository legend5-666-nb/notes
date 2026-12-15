# Git 学习笔记

> 来源：Learn Git Branching（关卡通关总结）+ 真实踩坑整理
> 日期：2026-12-15
> 说明：本文在「网站玩法」基础上按**真实 Git** 校正过；`fakeTeamwork` 等是学习网站专用的模拟命令，不属于 Git。

---

## 0. 先建立一个心智模型

- **提交（commit）**：一个快照节点，有唯一哈希值（如 `7c317d9`）
- **分支（branch）**：只是一根指向某个提交的「可移动指针」
- **HEAD**：指向「你此刻所在的位置」——通常是指向一个分支，再指向提交
- **提交树**：每个提交有一个或多个父提交，形成一棵树

```
        A --- B --- C   main
               \
                D   feature
```

- `main`、`feature` 只是指针；移动分支 = 移动指针，**不会改变已有提交**
- `HEAD -> main` 表示你现在在 main 分支上
- 在分离 HEAD 状态下提交，新提交不属于任何分支，要保留必须新建分支

---

## 1. 三个区域 + 状态查看

| 区域 | 英文 | 说明 |
|---|---|---|
| 工作区 | working directory | 你正在编辑的文件 |
| 暂存区 | staging area / index | `git add` 之后，准备进入下次提交 |
| 版本库 | repository | `git commit` 之后，进入历史 |

**修改必须 `git add` 才会被下一次提交包含。**

```bash
git status              # 当前状态（最常用）
git diff                # 工作区 vs 暂存区
git diff --staged       # 暂存区 vs 上次提交
git log --oneline --graph --all   # 看提交树
git add <file>          # 暂存单个文件
git add .               # 暂存全部
```

**`.gitignore`**：不想提交的文件（日志、构建产物、密钥）写进去，Git 会忽略。

---

## 2. 提交

```bash
git commit -m "message"
git commit --amend -m "新消息"     # 修改最近一次提交
```

`--amend` 会生成一个**新提交替换旧提交**（哈希会变）。已 push 且别人拉取过之后，不要再用。

---

## 3. 撤销与恢复

| 目的 | 命令 | 注意 |
|---|---|---|
| 取消暂存 | `git restore --staged <file>` | 只移出暂存区，**保留**修改 |
| 丢弃工作区修改 | `git restore <file>` | 修改会丢失，慎用 |
| 本地回退 | `git reset --hard <commit>` | 改写本地历史，已推送不可用 |
| 公共分支撤销 | `git revert <commit>` | **新增一个提交**反向抵消，可推送 |
| 修改最近提交 | `git commit --amend` | 推送前使用 |

**reset 三种模式：**

| 模式 | HEAD 移动 | 暂存区 | 工作区 |
|---|---|---|---|
| `--soft` | ✅ | 保留 | 保留 |
| `--mixed`（默认） | ✅ | 清空 | 保留 |
| `--hard` | ✅ | 清空 | **丢弃** |

旧写法对应：
- `git reset HEAD <file>` ≈ `git restore --staged <file>`
- `git checkout -- <file>` ≈ `git restore <file>`

---

## 4. 分支

```bash
git branch                    # 列出本地分支
git branch new-feature        # 创建分支
git switch new-feature        # 切换分支
git switch -c new-feature     # 创建并切换
git branch -f main HEAD~3     # 强制把 main 指到 HEAD~3
```

> ⚠️ `git branch -f` 不能对「当前所在的分支」执行。要移动当前分支，用 `git reset`。
> 参数含义：`git branch -f <分支名> <目标提交>`

**相对引用：**

| 写法 | 含义 |
|---|---|
| `HEAD^` / `HEAD^1` | 第一父提交 |
| `HEAD^2` | 第二父提交（merge 出来的提交才有） |
| `HEAD~n` | 沿第一父提交往前 n 个 |
| `HEAD~` | 等于 `HEAD~1` |

```bash
git switch --detach HEAD^2    # 分离 HEAD 到第二父提交
```

---

## 5. 合并：merge vs rebase

### git merge

```bash
git merge feature            # 在 main 上执行，把 feature 合进来
```

- 若当前分支是 `feature` 的祖先：**fast-forward**，指针直接前移，**不产生新提交**
- 否则产生一个 **merge commit**（有两个父提交）
- 同一个 merge 再合并一次不会重复生成节点

### git rebase

```bash
git rebase main feature      # 把 feature 接在 main 之后
```

- 结果：线性历史
- **会重写历史**：被移动的提交哈希全部改变
- 已推送且被共享的分支不要 rebase

### 对比

| | merge | rebase |
|---|---|---|
| 历史 | 保留分支结构 | 线性 |
| 哈希 | 原提交不变，新增 merge commit | 被移动提交的哈希改变 |
| 适用 | 共享分支、公共历史 | 本地分支、合并前整理 |
| 冲突 | 可能 | 可能，逐个提交解决 |

---

## 6. 提交的搬运

### cherry-pick

```bash
git cherry-pick <commit>
```

把指定提交**复制**到当前分支（产生新提交）。只知道哈希也能用。

### 交互式 rebase

```bash
git rebase -i HEAD~3         # 编辑最近 3 次提交
```

会打开编辑器，列出提交列表。常用操作：

| 指令 | 作用 |
|---|---|
| `pick` | 保留 |
| `reword` | 改提交信息 |
| `edit` | 停下来修改内容 |
| `squash` / `fixup` | 合并到上一个提交 |
| `drop` | 丢弃 |

> ⚠️ 是 `git rebase -i HEAD~n`，**不是 `-HEAD~`**。
> ⚠️ Learn Git Branching 里「拖按钮、点丢弃」是教学包装，真实 Git 要编辑 todo 文件。

---

## 7. 标签与描述

```bash
git tag v1.0 <commit>          # 轻量标签
git tag -a v1.0 -m "说明"      # 附注标签
git describe <ref>             # 输出 tag-numCommits-g<hash>
```

- 标签是固定锚点，**不随提交移动**
- `git describe` 输出 `v1.0-3-gabc123`：离 `v1.0` 有 3 个提交，当前提交哈希前缀 `abc123`
- 若该提交正好有标签，只输出标签名

---

## 8. 远程仓库

### 远程跟踪分支 origin/main

`origin/main` 是**本地对远程 main 的记忆**，只有 `fetch` / `pull` / `push` 成功时才更新。

```bash
git clone <url>     # 下载仓库并自动生成 origin 及跟踪分支
```

命名规范：`<remote>/<branch>`，如 `origin/main`、`upstream/dev`。

### 四个命令

| 命令 | 作用 |
|---|---|
| `git fetch origin` | 下载远程新提交，更新 `origin/main`，**不动本地 main** |
| `git merge origin/main` | 把远程的合并进本地 |
| `git pull` | fetch + merge（默认，可配置为 rebase） |
| `git push` | 上传本地提交 |

```bash
git fetch origin main
git merge origin/main
# 通常等价于 git pull
```

### push 的写法

```bash
git push origin main              # 本地 main → 远程 main
git push origin HEAD~1:main       # 本地 HEAD~1 → 远程 main
git push origin main:dev          # 本地 main → 远程 dev（不存在会创建）
git push origin :feature          # 删除远程 feature（source 留空）
```

**`git push` 不带参数**时行为由 `push.default` 配置决定。

### 跟踪分支

```bash
git switch -c feature origin/feature   # 创建并自动跟踪 origin/feature
git branch -u origin/main              # 给当前分支设置上游
git branch -u origin/main feature      # 给 feature 设置上游
git push -u origin main                # 首次推送并设置上游
```

### 远程拒绝（Remote Rejected）

如果 main 受保护（需要 PR），直接 push 会报：

```
! [remote rejected] main -> main
```

**解决**：新建分支 → push 该分支 → 在 GitHub 提 PR 合并。

---

## 9. Learn Git Branching 的模拟命令

这些**只在学习网站里有效**，不是真实 Git 命令：

- `git fakeTeamwork`（模拟远程有人提交）
- 界面上的拖拽、丢弃按钮（实时对应 `rebase -i`）

真实环境里对应：`git fetch` / `git push` 到真实远程仓库。

---

## 10. 真实场景速查

**每天写笔记并推送**
```bash
cd C:\Users\ace\Documents\notes
git status
git add .
git commit -m "docs: 添加 XXX 笔记"
git push
```

**本地落后远程**
```bash
git pull
git push
```

**撤销一次已推送的提交**
```bash
git revert <commit>
git push
```

**只要另一个分支的某个提交**
```bash
git cherry-pick <commit>
```

**改错最近一次提交（还没 push）**
```bash
git add <忘记加的文件>
git commit --amend --no-edit
```

**远程 main 被保护，本地提交推不上去**（Learn Git Branching 的经典关卡）
```bash
git switch -c feature          # 用新分支承载本地 main 的提交
git push origin feature        # 推送新分支
git branch -f main origin/main # 本地 main 回退到远程 main 的位置
```

---

## 11. 原笔记纠错（易错点）

| 原笔记写法 | 正确写法/理解 |
|---|---|
| `git rebase -i` 后跟 `-HEAD~` | 应为 `git rebase -i HEAD~n` |
| `git pull` 是 merge 和 fetch 结合 | 顺序是 **fetch → merge** |
| 「revert 把节点挂在下面」 | revert 是**新增一个提交**反向抵消，原提交还在 |
| `git merge` 一定产生新提交 | **fast-forward 时不产生**，指针直接前移 |
| `git fakeTeamwork` | 学习网站模拟命令，不是真实 Git |
| `git chorry-pick` | `git cherry-pick` |
| 「reset 回退」 | 分 `--soft` / `--mixed` / `--hard` 三种模式 |
| `git branch -f` 能在当前分支用 | 不能，当前分支要用 `git reset` |

---

## 12. 一句话记忆

> **push 是上传，pull 是下载+合并，fetch 是只下载，rebase 是重排历史，merge 是保留历史，revert 是撤销但不删历史，reset 是本地改写历史。**
