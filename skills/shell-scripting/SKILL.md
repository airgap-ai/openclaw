---
name: shell-scripting
description: Shell scripting for automation, text processing, and system administration tasks
metadata:
  clawdbot:
    emoji: 🐚
---

# Shell Scripting - Shell 脚本编写

## 基础脚本模板

```bash
#!/bin/bash
set -euo pipefail

# 变量定义
NAME="World"
DATE=$(date +%Y-%m-%d)

# 函数定义
function greet() {
    echo "Hello, $1!"
}

# 主逻辑
greet "$NAME"
echo "Today is $DATE"
```

## 文本处理

```bash
# 查找替换
sed -i 's/old/new/g' file.txt

# 提取特定行
awk 'NR==5' file.txt

# 统计行数
wc -l file.txt

# 排序去重
sort file.txt | uniq
```

## 文件操作

```bash
# 批量重命名
for file in *.txt; do
    mv "$file" "${file%.txt}.bak"
done

# 查找文件
find . -name "*.log" -mtime +7

# 压缩备份
tar -czf backup-$(date +%Y%m%d).tar.gz /path/to/backup
```

## 系统监控

```bash
# 磁盘使用
 df -h | grep -E '^/dev'

# 内存使用
free -h

# 进程监控
ps aux --sort=-%mem | head -10
```
