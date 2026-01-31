---
name: screenshot-web
description: Web page screenshot capabilities using headless browsers
metadata:
  clawdbot:
    emoji: 📸
    requires:
      bins: ["chromium", "google-chrome"]
    install:
      - id: playwright
        kind: pip
        packages: ["playwright"]
        bins: ["playwright"]
        post_install: "playwright install chromium"
---

# Screenshot Web - 网页截图工具

提供网页截图、长截图、PDF 导出等功能。

## 安装

```bash
pip install playwright
playwright install chromium
```

## 使用方法

### 命令行截图
```bash
# 基础截图
playwright screenshot https://example.com output.png

# 长截图（完整页面）
playwright screenshot --full-page https://example.com full.png

# 指定浏览器大小
playwright screenshot --viewport-size="1920,1080" https://example.com desktop.png

# 移动端截图
playwright screenshot --viewport-size="375,667" --device="iPhone 12" https://example.com mobile.png
```

### Python 脚本截图
```python
from playwright.sync_api import sync_playwright

def screenshot(url, output_path, full_page=True):
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page(viewport={"width": 1920, "height": 1080})
        page.goto(url)
        page.screenshot(path=output_path, full_page=full_page)
        browser.close()

def pdf_export(url, output_path):
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.goto(url)
        page.pdf(path=output_path, format="A4")
        browser.close()
```

### 批量截图
```python
from playwright.sync_api import sync_playwright

def batch_screenshot(urls, output_dir="./screenshots"):
    import os
    os.makedirs(output_dir, exist_ok=True)
    
    with sync_playwright() as p:
        browser = p.chromium.launch()
        
        for i, url in enumerate(urls):
            page = browser.new_page()
            page.goto(url)
            page.screenshot(path=f"{output_dir}/screenshot_{i}.png")
            page.close()
        
        browser.close()
```

## 高级功能

### 等待元素加载后截图
```python
page.goto(url)
page.wait_for_selector(".content-loaded")
page.screenshot(path="output.png")
```

### 模拟登录后截图
```python
page.goto("https://example.com/login")
page.fill("#username", "user")
page.fill("#password", "pass")
page.click("#submit")
page.wait_for_navigation()
page.screenshot(path="dashboard.png")
```
