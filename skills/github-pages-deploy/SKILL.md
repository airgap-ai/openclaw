---
name: github-pages-deploy
description: Deploy static websites to GitHub Pages using SSH authentication and subdirectory structure for showcase
metadata:
  clawdbot:
    emoji: 🚀
---

# GitHub Pages Deploy - 静态网站发布到 GitHub Pages

用于将生成的静态网站（HTML/CSS/JS）发布到 GitHub Pages，支持子目录结构管理多个项目。

## 前置条件

1. **SSH 密钥已配置** - GitHub 账号已添加 SSH 公钥
2. ** showcase 仓库已创建** - 用于存放多个项目的展示
3. **GitHub Pages 已启用** - 在仓库 Settings → Pages 中启用

## 快速使用

### 1. 创建新的项目目录

```bash
# 在 showcase 目录下创建新项目
mkdir -p /home/node/clawd/showcase/PROJECT_NAME
cd /home/node/clawd/showcase/PROJECT_NAME

# 创建 index.html
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>My Project</title>
</head>
<body>
    <h1>Hello World</h1>
</body>
</html>
EOF
```

### 2. 推送到 GitHub

```bash
cd /home/node/clawd/showcase
git add PROJECT_NAME/
git commit -m "Add PROJECT_NAME website"
git push origin main
```

### 3. 访问网站

等待 1-2 分钟后访问：
```
https://airgap-ai.github.io/showcase/PROJECT_NAME/
```

## 完整流程示例

### 场景：发布监控面板网站

```bash
# 1. 创建项目目录
mkdir -p /home/node/clawd/showcase/monitor-dashboard
cd /home/node/clawd/showcase/monitor-dashboard

# 2. 生成网站内容（可以是手动编写或由 AI 生成）
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>监控面板</title>
    <style>
        body { font-family: sans-serif; background: #1a1a2e; color: #fff; }
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 监控面板</h1>
        <p>实时监控数据...</p>
    </div>
</body>
</html>
EOF

# 3. 推送到 GitHub
cd /home/node/clawd/showcase
git add monitor-dashboard/
git commit -m "Add monitor dashboard"
git push origin main

# 4. 等待部署完成，访问：
# https://airgap-ai.github.io/showcase/monitor-dashboard/
```

## 目录结构规范

```
showcase/
├── index.html              # 导航首页（手动维护项目列表）
├── project1/               # 项目1
│   └── index.html
├── project2/               # 项目2
│   └── index.html
└── ...
```

## 导航首页模板

创建 `showcase/index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>Showcase - 项目展示</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            min-height: 100vh;
            color: #fff;
            padding: 40px 20px;
        }
        .container { max-width: 800px; margin: 0 auto; }
        .header { text-align: center; padding: 40px 0; }
        .header h1 {
            font-size: 3em;
            background: linear-gradient(135deg, #e94560, #ff6b6b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .project-card {
            background: rgba(255,255,255,0.05);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 20px;
            text-decoration: none;
            display: block;
            color: inherit;
            transition: transform 0.3s;
        }
        .project-card:hover {
            transform: translateY(-5px);
            background: rgba(255,255,255,0.08);
        }
        .project-card h2 { color: #e94560; margin-bottom: 10px; }
        .project-card p { color: #a0a0a0; }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎨 Showcase</h1>
            <p>临时项目展示空间</p>
        </div>
        <a href="project1/" class="project-card">
            <h2>📊 项目名称1</h2>
            <p>项目描述...</p>
        </a>
        <a href="project2/" class="project-card">
            <h2>🚀 项目名称2</h2>
            <p>项目描述...</p>
        </a>
    </div>
</body>
</html>
```

## GitHub API 动态数据（可选）

如果需要显示 GitHub 项目的动态数据（如 commits、issues）：

```javascript
// 在 HTML 中添加 JavaScript
async function loadCommits() {
    const response = await fetch('https://api.github.com/repos/OWNER/REPO/commits?per_page=5');
    const commits = await response.json();
    // 渲染提交记录...
}

async function loadIssues() {
    const response = await fetch('https://api.github.com/repos/OWNER/REPO/issues?state=open&sort=comments&direction=desc&per_page=5');
    const issues = await response.json();
    // 渲染 Issues...
}

// 页面加载时获取数据
window.addEventListener('load', () => {
    loadCommits();
    loadIssues();
});
```

**注意**：GitHub API 未认证情况下每小时限 60 次请求。

## 故障排除

### 1. 403 Permission denied
```bash
# 检查 SSH 连接
ssh -T git@github.com

# 如果失败，重新配置 SSH 密钥
ssh-keygen -t ed25519 -C "clawdbot@clawd.bot" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub
# 将公钥添加到 GitHub Settings → SSH Keys
```

### 2. 网站 404
- 确认 GitHub Pages 已启用（Settings → Pages）
- 确认推送的是 `main` 分支
- 等待 1-2 分钟让 GitHub 完成部署

### 3. 样式不生效
- 检查 CSS 路径是否正确（相对路径 `./style.css`）
- 确保所有资源文件已 `git add` 并提交

## 访问地址格式

```
https://USERNAME.github.io/REPO_NAME/PROJECT_NAME/
```

示例：
- 导航首页：`https://airgap-ai.github.io/showcase/`
- 子项目1：`https://airgap-ai.github.io/showcase/project1/`
- 子项目2：`https://airgap-ai.github.io/showcase/project2/`

## 与其他部署方案对比

| 方案 | 优点 | 缺点 |
|------|------|------|
| **GitHub Pages** | 免费、稳定、自动部署 | 需要 GitHub 账号、仓库 |
| Vercel | CDN 全球加速、自动部署 | 需要登录 Vercel |
| Netlify | 功能丰富、表单处理 | 需要登录 Netlify |
| Cloudflare Pages | 集成 CDN、速度快 | 需要 Cloudflare 账号 |

**推荐**：GitHub Pages 最适合快速展示静态网页项目。