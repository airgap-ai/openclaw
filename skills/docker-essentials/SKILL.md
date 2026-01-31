---
name: docker-essentials
description: Docker container management, image building, and container orchestration basics
metadata:
  clawdbot:
    emoji: 🐳
---

# Docker Essentials - Docker 基础操作

## 容器管理

```bash
# 查看运行中的容器
docker ps

# 查看所有容器
docker ps -a

# 启动/停止/重启容器
docker start <container_id>
docker stop <container_id>
docker restart <container_id>

# 进入容器
docker exec -it <container_id> /bin/bash

# 删除容器
docker rm <container_id>

# 查看容器日志
docker logs -f <container_id>
```

## 镜像管理

```bash
# 列出镜像
docker images

# 拉取镜像
docker pull nginx:latest

# 删除镜像
docker rmi <image_id>

# 构建镜像
docker build -t myapp:v1 .

# 保存/加载镜像
docker save -o myapp.tar myapp:v1
docker load -i myapp.tar
```

## Docker Compose

```bash
# 启动服务
docker-compose up -d

# 停止服务
docker-compose down

# 查看日志
docker-compose logs -f

# 重建服务
docker-compose up -d --build
```
