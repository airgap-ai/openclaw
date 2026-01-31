---
name: project-manager
description: 项目管理工具 - 管理 Git 项目、部署和开发工作流
metadata:
  clawdbot:
    emoji: 📁
---

# Project Manager - 项目管理工具

## 项目目录结构

```
/home/node/clawd/projects/
├── web/           # Web 项目
├── backend/       # 后端项目
├── mobile/        # 移动端项目
├── scripts/       # 脚本工具
└── docs/          # 文档项目
```

## 快速命令

### 创建新项目
```bash
# Web 项目
mkdir -p /home/node/clawd/projects/web/my-project
cd /home/node/clawd/projects/web/my-project
git init

# 后端项目
mkdir -p /home/node/clawd/projects/backend/my-api
cd /home/node/clawd/projects/backend/my-api
git init
```

### Git 快捷操作
```bash
# 查看所有项目状态
for dir in /home/node/clawd/projects/*/; do
  echo "=== $dir ==="
  cd "$dir" && git status --short 2>/dev/null || echo "Not a git repo"
done

# 批量更新所有项目
for dir in /home/node/clawd/projects/*/; do
  cd "$dir"
  if [ -d .git ]; then
    git pull
  fi
done
```

## 部署流程

### 1. 准备项目
```bash
cd /home/node/clawd/projects/web/my-project
# 开发代码...
git add .
git commit -m "准备部署"
```

### 2. 静态网站部署 (使用 deploy-tools skill)
```bash
# 方式1: GitHub Pages
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main

# 方式2: Vercel (需本地登录后部署)
# 将项目复制到本地: scp -r user@server:/home/node/clawd/projects/web/my-project ./
# cd my-project && npx vercel --prod
```

### 3. 后端部署
```bash
# Docker 部署
cd /home/node/clawd/projects/backend/my-api
docker build -t my-api .
docker run -d -p 3000:3000 my-api
```

## 相关技能

- **git-advanced** - Git 高级操作
- **deploy-tools** - 静态网站部署
- **github-pages-deploy** - GitHub Pages 部署
- **docker-essentials** - Docker 容器管理

## 项目清单

| 项目 | 路径 | 类型 | 状态 |
|------|------|------|------|
| (待添加) | /home/node/clawd/projects/ | - | - |

---
*使用此技能管理你的所有开发项目*
