---
name: media-tools
description: Media download and processing tools including video, audio, screenshot capabilities
metadata:
  clawdbot:
    emoji: 🎬
    requires:
      bins: ["yt-dlp", "ffmpeg", "you-get"]
    install:
      - id: pip
        kind: pip
        packages: ["yt-dlp", "you-get"]
        bins: ["yt-dlp", "you-get"]
      - id: apt
        kind: apt
        packages: ["ffmpeg"]
        bins: ["ffmpeg"]
---

# Media Tools - 媒体下载与处理工具

增强 AI 助手的媒体处理能力，包括视频下载、音频提取、格式转换等功能。

## 安装

```bash
# 安装 yt-dlp (YouTube/B站等视频下载)
pip install -U yt-dlp

# 安装 you-get (国内视频平台)
pip install you-get

# 安装 ffmpeg (音视频处理)
# Ubuntu/Debian:
sudo apt-get install ffmpeg
# macOS:
brew install ffmpeg
# Windows: 下载并添加到 PATH
```

## 视频下载

### 下载 YouTube/B站视频
```bash
# 基本下载
yt-dlp "https://www.youtube.com/watch?v=xxxxx"

# 指定格式和清晰度
yt-dlp -f "bestvideo[height<=1080]+bestaudio/best" "URL"

# 下载字幕
yt-dlp --write-subs --sub-langs zh-CN,en "URL"

# 仅提取音频
yt-dlp -x --audio-format mp3 "URL"
```

### 下载国内平台 (you-get)
```bash
# B站、抖音、快手、小红书等
you-get "https://www.bilibili.com/video/BVxxxxx"

# 指定下载路径
you-get -o /path/to/save "URL"

# 查看视频信息
you-get -i "URL"
```

## 视频信息提取

### 提取视频元数据
```bash
yt-dlp --dump-json "URL" | jq -r '.title, .description, .duration'
```

### 列出可用格式
```bash
yt-dlp -F "URL"
```

## 音频处理

### 提取音频
```bash
ffmpeg -i input.mp4 -vn -acodec copy output.aac
ffmpeg -i input.mp4 -vn -ar 44100 -ac 2 -b:a 192k output.mp3
```

### 转换格式
```bash
ffmpeg -i input.mp4 output.avi
ffmpeg -i input.mp3 output.wav
```

## 直播流录制

```bash
# 录制 m3u8 直播流
ffmpeg -i "http://example.com/live.m3u8" -c copy output.mp4

# 录制 60 秒
ffmpeg -i "http://example.com/live.m3u8" -t 60 -c copy output.mp4
```

## 截图与缩略图

### 视频截图
```bash
# 提取第 10 秒的帧
ffmpeg -i input.mp4 -ss 00:00:10 -vframes 1 output.jpg

# 每 10 秒截一张图
ffmpeg -i input.mp4 -vf fps=1/10 output_%03d.jpg
```

## Python 脚本集成

```python
import subprocess

def download_video(url, output_path="./"):
    """下载视频"""
    cmd = ["yt-dlp", "-o", f"{output_path}/%(title)s.%(ext)s", url]
    subprocess.run(cmd, check=True)

def extract_audio(video_path, output_mp3):
    """提取音频"""
    cmd = ["ffmpeg", "-i", video_path, "-vn", "-ar", "44100", 
           "-ac", "2", "-b:a", "192k", output_mp3]
    subprocess.run(cmd, check=True)

def get_video_info(url):
    """获取视频信息"""
    import json
    result = subprocess.run(
        ["yt-dlp", "--dump-json", "--no-download", url],
        capture_output=True, text=True
    )
    return json.loads(result.stdout)
```

## 使用示例

```bash
# 下载 B 站视频并提取字幕
yt-dlp --write-subs --sub-langs zh-CN "https://www.bilibili.com/video/BVxxxxx"

# 批量下载列表
yt-dlp -a urls.txt

# 下载播放列表
yt-dlp -f 'best[height<=720]' --yes-playlist "PLAYLIST_URL"
```

## 注意事项

- 遵守版权法规，仅用于学习研究
- 部分平台可能需要登录 Cookie
- yt-dlp 支持 1000+ 网站，包括 B站、YouTube、Twitter 等
