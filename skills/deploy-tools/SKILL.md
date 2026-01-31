---
name: deploy-tools
description: Static website deployment tools and guides
metadata:
  clawdbot:
    emoji: 🚀
---

# Deploy Tools - 静态网站部署工具

## 快速部署选项

### 1. GitHub Pages (免费，推荐)
```bash
# 步骤
1. 在 GitHub 创建仓库
2. 上传 index.html
3. Settings → Pages → 选择分支
4. 访问 https://用户名.github.io/仓库名
```

### 2. Vercel (免费，需要登录)
```bash
npm i -g vercel
vercel login
vercel --prod
```

### 3. Surge.sh (简单，需要登录)
```bash
npx surge
# 输入邮箱密码即可
```

### 4. Netlify (免费，需要登录)
```bash
npm i -g netlify-cli
netlify login
netlify deploy --prod
```

### 5. Cloudflare Pages
```bash
# 通过 Wrangler CLI
npm i -g wrangler
wrangler login
wrangler pages deploy .
```

## 当前环境限制

由于当前环境是服务器/容器环境：
- ❌ 无法直接登录第三方服务
- ❌ 无法打开浏览器进行 OAuth 认证
- ✅ 可以准备部署文件
- ✅ 可以提供部署命令

## 本地部署指南

对于已创建的项目（如 clawdbot-advanced-guide）：

```bash
# 方法1: 复制到本地后部署
scp -r user@server:/home/node/clawd/clawdbot-advanced-guide ./
cd clawdbot-advanced-guide
npx vercel --prod

# 方法2: 直接使用 GitHub Pages
git init
git remote add origin https://github.com/用户名/仓库名.git
git add .
git commit -m "init"
git push -u origin main
# 然后在 GitHub Settings 中开启 Pages
```

## 临时预览方案

如需临时分享 HTML 文件：

```bash
# 1. 启动本地服务器
python3 -m http.server 8888

# 2. 使用 ngrok 暴露公网
ngrok http 8888

# 3. 或使用 cloudflared
c cloudflared tunnel --url http://localhost:8888
```

## 已准备的项目

**Clawdbot 进阶指南**
- 路径: `/home/node/clawd/clawdbot-advanced-guide/`
- 文件: index.html
- 大小: ~18KB
- 状态: 待部署

可以复制到本地后进行上述任一种部署！
