---
name: git-advanced
description: Advanced Git operations including branching strategies, conflict resolution, commit history management, and repository maintenance
metadata:
  clawdbot:
    emoji: 🌿
---

# Git Advanced - 高级 Git 操作

## 常用操作

### 分支管理
```bash
# 查看分支树
git log --graph --oneline --all --decorate

# 创建并切换到新分支
git checkout -b feature/new-feature

# 合并分支
git checkout main
git merge feature/new-feature --no-ff

# 变基
git rebase main
```

### 提交管理
```bash
# 修改最后一次提交
git commit --amend -m "新的提交信息"

# 交互式变基（修改历史）
git rebase -i HEAD~3

# 撤销提交但保留更改
git reset --soft HEAD~1

# 撤销提交并丢弃更改
git reset --hard HEAD~1
```

### 冲突解决
```bash
# 查看冲突文件
git diff --name-only --diff-filter=U

# 解决冲突后标记
git add <conflicted-file>
git rebase --continue
```

### 仓库维护
```bash
# 清理未跟踪文件
git clean -fd

# 压缩仓库
git gc --aggressive --prune=now

# 查看仓库大小
du -sh .git
```
